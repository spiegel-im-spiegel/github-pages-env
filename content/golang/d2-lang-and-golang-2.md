+++
title = "D2 言語と UML 番外 (2)： D2 コードを Go で組む"
date =  "2026-12-22T17:32:11+09:00"
description = "前回は D2 のソースコードをコンパイルして画像データに変換するところまで行ったが，今回は D2 のコードを Go で組む方法について紹介する。"
isCJKLanguage = true
image = "/images/attention/go-logo_blue.png"
tags = [ "programming", "golang", "d2-lang", "package" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
+++

[前回][D2 機能を Go ツールに組み込む]に引き続き [golang]({{< rlnk "/golang/" >}} "プログラミング言語 Go") セクションでお送りする。

## 目次

1. [d2 コマンドのインストール]
2. [先に C4 モデルについて書いておくか]
3. [書体とフォント]
4. [D2 機能を Go ツールに組み込む]（番外編1）
5. [D2 コードを Go で組む]（番外編2） ← イマココ

[d2 コマンドのインストール]: {{< ref "/remark/2026/11/d2-lang-and-uml-1.md">}} "D2 言語と UML (1)： d2 コマンドのインストール"
[先に C4 モデルについて書いておくか]: {{< ref "/remark/2026/11/d2-lang-and-uml-2.md">}} "D2 言語と UML (2)： 先に C4 モデルについて書いておくか"
[書体とフォント]: {{< ref "/remark/2026/12/d2-lang-and-uml-3.md">}} "D2 言語と UML (3)： 書体とフォント"
[D2 機能を Go ツールに組み込む]: {{< ref "/golang/d2-lang-and-golang.md" >}} "D2 言語と UML 番外 (1)： D2 機能を Go ツールに組み込む"
[D2 コードを Go で組む]: {{< ref "/golang/d2-lang-and-golang-2.md" >}} "D2 言語と UML 番外 (2)： D2 コードを Go で組む"

## D2 コードを Go で組む

[前回][D2 機能を Go ツールに組み込む]は [D2] のソースコードをコンパイルして画像データに変換するところまで行ったが，今回は [D2] のコードを Go で組む方法について紹介する。

[D2] のコードを Go で組むには [`github.com/d2lang/d2`]`/d2oracle` パッケージを使う。
最初に完成形を挙げておこう。

```go
package main

import (
    "bytes"
    "context"
    "fmt"
    "io"
    "os"
    "strings"

    "github.com/d2lang/d2/d2compiler"
    "github.com/d2lang/d2/d2format"
    "github.com/d2lang/d2/d2graph"
    "github.com/d2lang/d2/d2layouts/d2dagrelayout"
    "github.com/d2lang/d2/d2lib"
    "github.com/d2lang/d2/d2oracle"
    "github.com/d2lang/d2/d2renderers/d2svg"
)

func main() {
    // Create an empty graph/canvas
    graph, _, err := d2compiler.Compile("", strings.NewReader(""), nil) // compile options are empty for now
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }

    // Create a node "n1" in root of the graph
    graph, node1, err := d2oracle.Create(graph, nil, "n1")
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    graph, err = d2oracle.Set(graph, nil, node1+".shape", nil, new("c4-person")) // set shape of node "n1" to "c4-person"
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    graph, err = d2oracle.Set(graph, nil, node1, new("md"), new("## Albert Einstein\n\n1879-03-14 -- 1955-04-18")) // set markdown content for node "n1"
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }

    // Create a node "n2" in root of the graph
    graph, node2, err := d2oracle.Create(graph, nil, "n2")
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    graph, err = d2oracle.Set(graph, nil, node2+".shape", nil, new("rectangle")) // set shape of node "n2" to "rectangle"
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    graph, err = d2oracle.Set(graph, nil, node2, new("tex"), new("E=mc^2")) // set LaTeX content for node "n2"
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }

    // Create an edge from "n1" to "n2"
    graph, edge, err := d2oracle.Create(graph, nil, strings.Join([]string{node1, node2}, "->"))
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    graph, err = d2oracle.Set(graph, nil, edge, nil, new("Special relativity (1905)")) // set text for the edge "n1 -> n2"
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }

    // store text representation of the graph AST (Abstract Syntax Tree)
    source := d2format.Format(graph.AST)

    // Print text representation of the graph AST (Abstract Syntax Tree) to stderr
    fmt.Fprintln(os.Stderr, source)

    // compile the D2 source into a diagram
    diagram, _, err := d2lib.Compile(context.Background(), source, &d2lib.CompileOptions{
        LayoutResolver: func(engine string) (d2graph.LayoutGraph, error) {
            return d2dagrelayout.DefaultLayout, nil
        },
    })
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    // render the diagram into SVG bytes
    svgBytes, err := d2svg.Render(diagram, &d2svg.RenderOpts{
        Pad:     new(int64(10)),  // Set padding for the SVG rendering
        ThemeID: new(int64(200)), // Set theme for the SVG rendering
    })
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    // write SVG bytes to stdout
    if _, err := io.Copy(os.Stdout, bytes.NewReader(svgBytes)); err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
}
```

ひとつずつ解説していこう。

まず最初に，空の `d2graph.Graph` 構造体を作成する。

```go
// Create an empty graph/canvas
graph, _, err := d2compiler.Compile("", strings.NewReader(""), nil) // compile options are empty for now
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
```

ベースになる [D2] ソースコードを与えることもできる。

```go {hl_lines=[1]}
graph, _, err := d2compiler.Compile("", strings.NewReader("n1 -> n2"), nil)
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
```

`d2compiler.Compile()` 関数は[前回][D2 機能を Go ツールに組み込む]の `d2lib.Compile()` 関数とは異なるので注意。
というか `d2lib.Compile()` 内部で `d2compiler.Compile()` を呼んでるんだけどね。

話を戻して，次に1つ目のノード `n1` を定義する。

```go
// Create a node "n1" in root of the graph
graph, node1, err := d2oracle.Create(graph, nil, "n1")
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
graph, err = d2oracle.Set(graph, nil, node1+".shape", nil, new("c4-person")) // set shape of node "n1" to "c4-person"
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
graph, err = d2oracle.Set(graph, nil, node1, new("md"), new("## Albert Einstein\n\n1879-03-14 -- 1955-04-18")) // set markdown content for node "n1"
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
```

`d2oracle.Create()` 関数でオブジェクトを生成し `d2oracle.Set()` 関数で形状とラベルを定義している。
ラベルは markdown 形式になっている点に注目。
返り値の `node1` は文字列で，上のコードでは `"n1"` が格納されている。
この `node1` の値が `d2oracle.Set()` 関数を呼び出す際のキーになっていて，例えば形状を設定する場合は `node1+".shape"` などと指定できる。

`d2oracle.Set()` 関数の第4および第5引数の型は `*string` である点に注意。
昔はリテラルの文字列を直接ポインタにして渡せなかったが，最近のバージョンは `new("文字列")` のように，組み込みの `new()` 関数の引数に直接リテラル値を渡せるようになった[^n1]。

[^n1]: [Go] 1.25 までは `new()` 関数の引数には型しか指定できなかったが 1.26 から値（式を含む）も指定できるようになった（返り値は値を格納したインスタンスへのポインタ）。ちなみに，引数に型を指定した場合には，指定した型のゼロ値が生成したインスタンスに格納される（返り値は生成したインスタンスへのポインタ）。

続けて2つ目のノードを定義しよう。

```go
// Create a node "n2" in root of the graph
graph, node2, err := d2oracle.Create(graph, nil, "n2")
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
graph, err = d2oracle.Set(graph, nil, node2+".shape", nil, new("rectangle")) // set shape of node "n2" to "rectangle"
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
graph, err = d2oracle.Set(graph, nil, node2, new("tex"), new("E=mc^2")) // set LaTeX content for node "n2"
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
```

`n2` ノードの形状を明示的に `rectangle` としたが，実は既定で矩形になるので，この指定は省略可能である。
ラベルを TeX 数式形式で設定している点に注目。

さらに `n1` ノードと `n2` ノードを繋ぐエッジを作成する。

```go
    // Create an edge from "n1" to "n2"
    graph, edge, err := d2oracle.Create(graph, nil, strings.Join([]string{node1, node2}, "->"))
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
    graph, err = d2oracle.Set(graph, nil, edge, nil, new("Special relativity (1905)")) // set text for the edge "n1 -> n2"
    if err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        return
    }
```

エッジのラベルは平文テキストなので `d2oracle.Set()` 関数の第4引数には `nil` をセットしている。

作成したグラフを [D2] ソースコードに変換しよう。

```go
// store text representation of the graph AST (Abstract Syntax Tree)
source := d2format.Format(graph.AST)
```

返り値の `source` は `string` 型で，D2 のソースコードが格納されている。

`source` の内容を標準エラー出力へ，画像データに変換したものを標準出力に出力する。

```go
// Print text representation of the graph AST (Abstract Syntax Tree) to stderr
fmt.Fprintln(os.Stderr, source)

// compile the D2 source into a diagram
diagram, _, err := d2lib.Compile(context.Background(), source, &d2lib.CompileOptions{
    LayoutResolver: func(engine string) (d2graph.LayoutGraph, error) {
        return d2dagrelayout.DefaultLayout, nil
    },
})
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
// render the diagram into SVG bytes
svgBytes, err := d2svg.Render(diagram, &d2svg.RenderOpts{
    Pad:     new(int64(10)),  // Set padding for the SVG rendering
    ThemeID: new(int64(200)), // Set theme for the SVG rendering
})
if err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
// write SVG bytes to stdout
if _, err := io.Copy(os.Stdout, bytes.NewReader(svgBytes)); err != nil {
    fmt.Fprintln(os.Stderr, "error:", err)
    return
}
```

グラフデータを一度 [D2] ソースコードに変換してから画像データにコンパイルするのは大いなる無駄に見えるのだが，グラフデータから直接 `*d2target.Diagram` 型のデータにコンパイルする公開関数が用意されてないようなので，こんな作りになっている。

画像データへのコンパイルについては[前回の記事][D2 機能を Go ツールに組み込む]を参照のこと。
なお，今回はレイアウトエンジンを DAGRE 固定，カラーテーマを "Dark mauve" (200) にしている。

ということで，ひと通り解説したところで実際に動かしてみよう。

```text
$ go run main.go > output.svg
n1: |md
  ## Albert Einstein

  1879-03-14 -- 1955-04-18
| {shape: c4-person}
n2: |tex E=mc^2 | {shape: rectangle}
n1 -> n2: Special relativity (1905)
```

`output.svg` の内容は以下の通り。

{{< fig-img src="./output.png" title="output.svg" link="./output.svg" >}}

ゼロからグラフを組み立てる場合は，これまで述べたように `d2oracle.Create()` および `d2oracle.Set()` の2つあれば大抵は足りると思うが，よく使う関数として以下のものがある。

{{< div-ai type="markdown" >}}
| 関数 | 用途 | 使い方の例 |
|:---|:---|:---|
| `Create` | 図形や接続を作成します。 | `g, id, err := d2oracle.Create(g, nil, "Audit")` |
| `Set` | ラベルやプロパティを設定します。 | `g, err = d2oracle.Set(g, nil, id+".style.stroke", nil, &color)` |
| `Delete` | 図形，接続，またはプロパティを削除します。 | `g, err = d2oracle.Delete(g, nil, id+".style.stroke")` |
| `Rename` | 要素の名前を変更し，参照先も更新します。 | `g, name, err := d2oracle.Rename(g, nil, "Payments.charge", "capture")` |
| `Move` | 要素を別のコンテナへ移動します。 | `g, err = d2oracle.Move(g, nil, "Audit", "Payments.Audit", true)` |
{{< /div-ai >}}

この表は [Kagi Assistant] に作ってもらった。
こういうのは助かる。

## ブックマーク

- [D2 Oracle | D2 Documentation](https://d2lang.com/tour/api/)
- [GitHub - apodgorbunschih/d2-cheatsheet](https://github.com/apodgorbunschih/d2-cheatsheet)

[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
[Go]: https://go.dev/ "The Go Programming Language"
[D2]: https://d2lang.com/ "D2: Declarative Diagramming -- A modern language that turns text to diagrams"
[`github.com/d2lang/d2`]: https://pkg.go.dev/github.com/d2lang/d2 "d2 command - github.com/d2lang/d2 - Go Packages"

## 参考図書

{{< linkcard "9e8d8f717b1d1d85b0da7f07cb10a83b78d4227f" >}} <!-- プログラミング言語Go -->
{{< review-paapi "B0CFL1DK8Q" >}} <!-- Go言語 100Tips -->
{{< review-paapi "B0DNYMMBBQ" >}} <!-- Go言語で学ぶ並行プログラミング -->
