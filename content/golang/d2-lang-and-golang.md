+++
title = "D2 言語と UML 番外 (1)： D2 機能を Go ツールに組み込む"
date =  "2026-12-14T12:00:26+09:00"
description = "自前の Go 製ツールに D2 のソースコードを画像データに変換する機能を組み込む"
isCJKLanguage = true
image = "/images/attention/go-logo_blue.png"
tags = [ "programming", "golang", "d2-lang", "font", "package" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
+++

先日から [D2] について[調べている][d2 コマンドのインストール]のだが，コンパイラである `d2` コマンドは [Go] 製で，機能の多くを API として公開しているらしい[^d1]。
ということは，自前のツールに [D2] のソースコードを画像データに変換する機能を組み込むこともできるわけだ。
さっそく試してみよう。

[^d1]: [D2] は他にも TinyGo 版や JavaScript 版（npm でインストール）がある。特に TinyGo 版は WebAssembly コードを出力できるので使い勝手の幅が広がるだろう。

## 目次

1. [d2 コマンドのインストール]
2. [先に C4 モデルについて書いておくか]
3. [書体とフォント]
4. [D2 機能を Go ツールに組み込む]（番外編） ← イマココ
5. [D2 コードを Go で組む]（番外編2）

[d2 コマンドのインストール]: {{< ref "/remark/2026/11/d2-lang-and-uml-1.md">}} "D2 言語と UML (1)： d2 コマンドのインストール"
[先に C4 モデルについて書いておくか]: {{< ref "/remark/2026/11/d2-lang-and-uml-2.md">}} "D2 言語と UML (2)： 先に C4 モデルについて書いておくか"
[書体とフォント]: {{< ref "/remark/2026/12/d2-lang-and-uml-3.md">}} "D2 言語と UML (3)： 書体とフォント"
[D2 機能を Go ツールに組み込む]: {{< ref "/golang/d2-lang-and-golang.md" >}} "D2 言語と UML 番外 (1)： D2 機能を Go ツールに組み込む"
[D2 コードを Go で組む]: {{< ref "/golang/d2-lang-and-golang-2.md" >}} "D2 言語と UML 番外 (2)： D2 コードを Go で組む"

## D2 ソースのコンパイル

[D2] のソースコードをコンパイルするパッケージは [`github.com/d2lang/d2`]`/d2lib`，コンパイル結果を画像データとして出力するのは [`github.com/d2lang/d2`]`/d2renderers/*` パッケージ群のようだ。

とりあえずコンパイルから試してみる。
こんな感じ。

```go
//go:build ignore

package main

import (
	"context"
	"fmt"
	"os"

	"github.com/d2lang/d2/d2lib"
)

const text = `
Hello -> World
Hello -> 世界
`

func main() {
	_, _, err := d2lib.Compile(context.TODO(), text, nil)
	if err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		return
	}
}
```

これを実行すると

```text
$ go run sample0a.go
error: no layout resolver configured for layout engine "dagre"
```

てな感じでエラーになった。
どうやらレイアウトエンジンは，こちらが明示的に指定する必要がありそうだ。

試行錯誤は割愛するが，最終的に以下のコードになった。

まず [`github.com/d2lang/d2`]`/d2layouts/*` パッケージ群を使って以下のようにレイアウトエンジンを定義する。

```go
// Layout functions for TALA layout engines
func talaLayout(ctx context.Context, g *d2graph.Graph) error {
	opts := d2talalayout.DefaultOptions()
	return d2talalayout.Layout(ctx, g, &opts) // TALA layout engine (default options)
}

// Layout functions for ELK layout engines
func elkLayout(ctx context.Context, g *d2graph.Graph) error {
	return d2elklayout.DefaultLayout(ctx, g) // ELK layout engine (default options)
}

// Layout functions for DAGRE layout engines
func dagreLayout(ctx context.Context, g *d2graph.Graph) error {
	return d2dagrelayout.DefaultLayout(ctx, g) // DAGRE layout engine (default options)
}
```

レイアウトエンジンのオプションはかなり細かく設定できるようだが，今回はデフォルト設定のままでいく。

このように定義したレイアウトエンジンを，`d2lib.Compile()` 関数の第3引数（コンパイル・オプション）として渡す。
ついでに，そのコンパイル部分も別関数にまとめよう。

```go
// Compile a diagram with the appropriate layout engine based on the input text
func compileDiagram(ctx context.Context, text string) (*d2target.Diagram, error) {
	diagram, _, err := d2lib.Compile(ctx, text, &d2lib.CompileOptions{
		LayoutResolver: func(engine string) (d2graph.LayoutGraph, error) {
			fmt.Fprintf(os.Stderr, "Using layout engine: %s\n", engine)
			switch engine {
			case "tala":
				return talaLayout, nil
			case "elk":
				return elkLayout, nil
			default:
				return dagreLayout, nil
			}
		},
	})
	return diagram, err
}
```

これを先ほどの `main()` 関数に組み込む。

```go {hl_lines=[7]}
const text = `
Hello -> World
Hello -> 世界
`

func main() {
	_, err := compileDiagram(context.TODO(), text)
	if err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		return
	}

}
```

では動かしてみよう。

```text
$ go run sample0b.go
Using layout engine: dagre
```

おっ，今度はうまくいったっぽい。
他のレイアウトエンジンも試してみよう。

```go
const (
	text1 = `
Hello -> World
Hello -> 世界
`
	text2 = `
vars: {
  d2-config: {
    layout-engine: elk
  }
}
Hello -> World
Hello -> 世界
`
	text3 = `
vars: {
  d2-config: {
    layout-engine: tala
  }
}
Hello -> World
Hello -> 世界
`
)

var texts = [3]string{text1, text2, text3}

func main() {
	ctx := context.TODO()
	for _, text := range texts {
		_, err := compileDiagram(ctx, text)
		if err != nil {
			fmt.Fprintln(os.Stderr, "error:", err)
			return
		}
	}
}
```

実行結果はこんな感じ。

```text
$ go run sample0c.go
Using layout engine: dagre
Using layout engine: elk
Using layout engine: tala
```

問題なさそうだね。

## コンパイル結果のレンダリング

### SVG 形式でのレンダリング

コンパイルの結果（`d2target.Diagram`）をレンダリングし，ファイルに出力する。
とりあえず SVG 形式でいいだろう。
他の関数の粒度を合わせて，レンダリングも関数にまとめる。

```go
// Render a diagram as an SVG file
func renderSVG(diagram *d2target.Diagram, output string) error {
	// Create the output file for the rendered SVG
	f, err := os.Create(output)
	if err != nil {
		return err
	}
	defer f.Close()

	b, err := d2svg.Render(diagram, &d2svg.RenderOpts{
		Pad: new(int64(10)), // Set padding for the SVG rendering
	})
	if err != nil {
		return err
	}
	_, err = f.Write(b)
	if err != nil {
		return err
	}
	return nil
}
```

としてみた。
`main()` 関数はこんな感じ。

```go {hl_lines=[27, "37-40"]}
const (
	text1 = `
Hello -> World
Hello -> 世界
`
	text2 = `
vars: {
  d2-config: {
    layout-engine: elk
  }
}
Hello -> World
Hello -> 世界
`
	text3 = `
vars: {
  d2-config: {
    layout-engine: tala
  }
}
Hello -> World
Hello -> 世界
`
)

var texts = [3]string{text1, text2, text3}
var svgs = [3]string{"output1.svg", "output2.svg", "output3.svg"}

func main() {
	ctx := context.TODO()
	for i, text := range texts {
		diagram, err := compileDiagram(ctx, text)
		if err != nil {
			fmt.Fprintln(os.Stderr, "error:", err)
			return
		}
		if err := renderSVG(diagram, svgs[i]); err != nil {
			fmt.Fprintln(os.Stderr, "error:", err)
			return
		}
	}
}
```

これを実行した結果のファイルがこれ。

{{< div-gen class="svg-width" >}}
{{< fig-img src="./output1.svg" title="output1.svg (dagre)" link="./output1.svg" >}}
{{< fig-img src="./output2.svg" title="output2.svg (elk)" link="./output2.svg" >}}
{{< fig-img src="./output3.svg" title="output3.svg (tala)" link="./output3.svg" >}}
{{< /div-gen >}}

問題なさそうだね。

### PNG 形式でのレンダリング

PNG 形式での出力もやっておこう。
レンダリング関数を以下に差し替える。

```go
// Render a diagram as a PNG file
func renderPNG(diagram *d2target.Diagram, output string) error {
	// Create the output file for the rendered PNG
	f, err := os.Create(output)
	if err != nil {
		return err
	}
	defer f.Close()

	b, err := d2raster.RenderPNG(context.Background(), diagram, &d2raster.RenderOpts{
		Pad: new(int64(10)), // Set padding for the PNG rendering
	})
	if err != nil {
		return err
	}
	_, err = f.Write(b)
	if err != nil {
		return err
	}
	return nil
}
```

これを実行すると

{{< fig-img src="./output1.png" title="output1.png (dagre)" link="./output1.png" >}}
{{< fig-img src="./output2.png" title="output2.png (elk)" link="./output2.png" >}}
{{< fig-img src="./output3.png" title="output3.png (tala)" link="./output3.png" >}}

おっと。
日本語が文字化けしちゃったよ。
そうか。
日本語フォントを指定しないと。

### 日本語フォントの指定

日本語フォントのロードは [`github.com/d2lang/d2`]`/d2renderers/d2fonts` パッケージを使って以下の通り。

```go
// Load a font from a .ttf file
func loadFont(path string) ([]byte, error) {
	if filepath.Ext(path) != ".ttf" {
		return nil, fmt.Errorf("expected .ttf file but %s has extension %s", path, filepath.Ext(path))
	}
	return os.ReadFile(path)
}

// Load a custom font family from .ttf files
func loadCustomFont() (*d2fonts.FontFamily, error) {
	regularTTF, err := loadFont("/path/to/fonts/BIZUDPGothic-Regular.ttf")
	if err != nil {
		return nil, err
	}
	boldTTF, err := loadFont("/path/to/fonts/BIZUDPGothic-Bold.ttf")
	if err != nil {
		return nil, err
	}
	return d2fonts.AddFontFamily(
		"custom",
		regularTTF, // regular font
		regularTTF, // italic font
		boldTTF,    // bold font
		boldTTF,    // semibold font
	)
}
```

今回使用する日本語フォントにはイタリック体（または斜体）やセミボールド体がないので他の書体で代用しているが，ご容赦を。
ともあれ，これで `compileDiagram()` 関数に以下の記述を追加する。

```go {hl_lines=[15]}
// Compile a diagram with the appropriate layout engine based on the input text
func compileDiagram(ctx context.Context, text string, fonts *d2fonts.FontFamily) (*d2target.Diagram, error) {
	diagram, _, err := d2lib.Compile(ctx, text, &d2lib.CompileOptions{
		LayoutResolver: func(engine string) (d2graph.LayoutGraph, error) {
			fmt.Fprintf(os.Stderr, "Using layout engine: %s\n", engine)
			switch engine {
			case "tala":
				return talaLayout, nil
			case "elk":
				return elkLayout, nil
			default:
				return dagreLayout, nil
			}
		},
		FontFamily: fonts,
	})
	return diagram, err
}
```

これで，もう一度処理してみた。

{{< fig-img src="./output1j.png" title="output1j.png (dagre)" link="./output1j.png" >}}
{{< fig-img src="./output2j.png" title="output2j.png (elk)" link="./output2j.png" >}}
{{< fig-img src="./output3j.png" title="output3j.png (tala)" link="./output3j.png" >}}

よーし，うむうむ，よーし。

## ライセンスについて

[D2] ツールは MPL-2.0 下でライセンスされている。

- [Mozilla Public License, version 2.0](https://www.mozilla.org/en-US/MPL/2.0/)
- [MPL 2.0 FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/)

MPL-2.0 は GPL にちょっと似ていて，オリジナルを改変（ファイル単位）して公衆に配布する場合は，改変物にも同一のライセンスを付与する必要がある。

オリジナルのコードを別の製品の一部として改変なしで利用する場合（ライブラリ利用など）は任意のライセンスを付与できる。
ただし MPL-2.0 の部分は利用者にライセンスや入手方法などを明示し，オリジナルへのアクセスを妨げないことが条件となる。

まぁ [Go] の場合は，外部パッケージとしてインポートして使うだけなら，後者の扱いでいいだろう。

[Go]: https://go.dev/ "The Go Programming Language"
[D2]: https://d2lang.com/ "D2: Declarative Diagramming -- A modern language that turns text to diagrams"
[`github.com/d2lang/d2`]: https://pkg.go.dev/github.com/d2lang/d2 "d2 command - github.com/d2lang/d2 - Go Packages"

## 参考図書

{{< linkcard "9e8d8f717b1d1d85b0da7f07cb10a83b78d4227f" >}} <!-- プログラミング言語Go -->
{{< review-paapi "B0CFL1DK8Q" >}} <!-- Go言語 100Tips -->
{{< review-paapi "B0DNYMMBBQ" >}} <!-- Go言語で学ぶ並行プログラミング -->
