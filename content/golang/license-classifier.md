+++
title = "ライセンスファイルを探して推定する"
date =  "2026-12-18T15:16:46+09:00"
description = "github.com/git-pkgs/licenses パッケージを使ってサンプルコードを組んでみた。"
isCJKLanguage = true
image = "/images/attention/go-logo_blue.png"
tags = [ "programming", "golang", "package", "license" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
+++

昔 Zenn で [`github.com/google/licenseclassifier`] というパッケージを紹介したのだが

- [ライセンスファイルからライセンスを推定する](https://zenn.dev/spiegel/articles/20220806-licenseclassifier)

2026-11-04 にアーカイブ化され read-only になってしまった。
v2.0 が出たのが4年前で，そこから新しいバージョンタグが打たれた様子もないので，使わない方がいいかもしれない。

AI に代替となる [Go] パッケージを調べてと指示したところ，以下の4つを提案してくれた。

{{< div-ai type="markdown" >}}
| パッケージ | 向いている用途と違い |
|---|---|
| [`github.com/google/licensecheck`](https://github.com/google/licensecheck) | **テキストを直接渡して判定する用途に近い候補です。** `Scan([]byte)` でライセンスID，入力中の位置，既知ライセンスに一致したテキストの割合を取得できます。複数ライセンスの連結も扱えます。一方，`licenseclassifier` のような類似度・信頼度の値を返すAPIではありません。 |
| [`chainguard.dev/license/detect`](https://pkg.go.dev/chainguard.dev/license/detect) | **リポジトリ内のライセンスファイルを探して分類する用途に向いています。** `fs.FS` を入力にして，ファイルの発見と分類を行い，結果には判定の確信度も含まれます。任意のテキストを直接分類するAPIではなく，ファイルツリーを調べる設計です。 |
| [`github.com/go-enry/go-license-detector/v4`](https://github.com/go-enry/go-license-detector) | **プロジェクト全体のライセンス調査や，改変されたライセンス文の候補検出に向いています。** ディレクトリを走査し，曖昧一致の候補を SPDX 名で返します。文書化された主なAPIはディレクトリ入力向けで，テキスト単体を渡す方式とは異なります。 |
| [`github.com/git-pkgs/licenses`](https://github.com/git-pkgs/licenses) | **テキスト単体の照合とリポジトリ走査の両方ができます。** ScanCode のルールコーパスを同梱し，オフラインで利用できます。完全一致や既知の可変部分を許容した照合が中心で，任意の編集に強いファジー一致ではありません。 |
{{< /div-ai >}}

- [`github.com/google/licensecheck`](https://github.com/google/licensecheck "GitHub - google/licensecheck: The licensecheck package classifies license files and heuristically determines how well they correspond to known open source licenses. · GitHub") は最終コミットが4年前で，ちょっと遠慮したい感じ
- [`chainguard.dev/license/detect`](https://pkg.go.dev/chainguard.dev/license/detect "detect package - chainguard.dev/license/detect - Go Packages") は，実は内部で [`github.com/google/licenseclassifier`] 使ってるんだよねぇ。なので，今回はパス
- [`github.com/go-enry/go-license-detector/v4`](https://github.com/go-enry/go-license-detector "GitHub - go-enry/go-license-detector: Reliable project licenses detector. · GitHub") も最終コミットが4年前で保守に不安がある。あと，依存パッケージが多い！
- [`github.com/git-pkgs/licenses`] は，最近のパッケージらしい。比較的活況なのもよい。いわゆるファジー一致ではないらしいが，依存パッケージが少なめなのは魅力

というわけで，今回は [`github.com/git-pkgs/licenses`] を使ってサンプルコードを組んでみた。

```go
package main

import (
    "context"
    "fmt"
    "os"
    "slices"

    "github.com/git-pkgs/licenses"
)

func main() {
    // Get the URL or path of the Go project directory from command-line arguments
    repos := ""
    if len(os.Args) <= 1 {
        fmt.Fprintln(os.Stderr, "error: missing Go project directory")
        return
    } else {
        repos = os.Args[1]
    }

    // Initialize the license matcher
    matcher, err := licenses.New()
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    // Configure scan options
    options := licenses.DefaultScanOptions()
    options.IncludeLegalFiles = true
    options.MaxDepth = 1

    // Scan the repository for licenses
    report, err := licenses.ScanRepository(context.Background(), matcher, repos, options)
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    for _, file := range report.Files {
        if _, ok := slices.BinarySearch(file.Roles, "license"); ok { // Only consider files with the "license" role
            for _, d := range file.Detections {
                fmt.Println("Detection:", d.Expression, d.Identification, d.Matches)
            }
        }
    }
}
```

先日 [D2] の[調査]({{< relref "./d2-lang-and-golang.md" >}} "D2 言語と UML 番外： D2 機能を Go ツールに組み込む")をしたときにダウンロードしたリポジトリがあるので，これでチェックしてみる。

```text
$ go run main.go /path/to/github.com/d2lang/d2
Detection: MPL-2.0 identified [{mpl-2.0.LICENSE [MPL-2.0] text exact 100 100 33 16756 }]
```

ふむむ。うまく動いてるっぽいな。

[`licenses`][`github.com/git-pkgs/licenses`]`.ScanOptions` は，走査するディレクトリの深さや並行処理の goroutine 数など，かなり細かく設定できるようなので，うまく使っていきたい。

{{< fig-quote class="nobox" type="markdown" title="scan.go" link="https://github.com/git-pkgs/licenses/blob/main/scan.go" lang="en">}}
```go
type ScanOptions struct {
    MaxDepth          int             // Maximum directory depth; zero disables the limit.
    MaxFiles          int             // Maximum number of visited files; zero disables the limit.
    MaxFileSize       int64           // Maximum bytes read per file; zero disables the limit.
    Workers           int             // Requested concurrent file scans, capped at 16.
    SkipDirs          map[string]bool // Directory base names to skip.
    NoDefaultSkip     bool            // Include hidden, dependency, build, cache, and test-data directories.
    IncludeLegalFiles bool            // Report legal files even when they contain no matches.
    ScannerVersion    string          // Scanner build version recorded in the report.
}
```
{{< /fig-quote >}}


[Go]: https://go.dev/ "The Go Programming Language"
[`github.com/google/licenseclassifier`]: https://github.com/google/licenseclassifier "google/licenseclassifier: A License Classifier"
[`github.com/git-pkgs/licenses`]: https://github.com/git-pkgs/licenses "GitHub - git-pkgs/licenses: Go library and CLI for fast license detection and repository scanning against ScanCode's rule corpus."
[D2]: https://d2lang.com/ "D2: Declarative Diagramming -- A modern language that turns text to diagrams"

## 参考図書

{{< linkcard "9e8d8f717b1d1d85b0da7f07cb10a83b78d4227f" >}} <!-- プログラミング言語Go -->
{{< review-paapi "B0CFL1DK8Q" >}} <!-- Go言語 100Tips -->
{{< review-paapi "B0DNYMMBBQ" >}} <!-- Go言語で学ぶ並行プログラミング -->
