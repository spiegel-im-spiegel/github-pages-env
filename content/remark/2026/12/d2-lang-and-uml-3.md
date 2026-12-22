+++
title = "D2 言語と UML (3)： 書体とフォント"
date =  "2026-12-08T16:26:18+09:00"
description = "組込みフォント / フォントの指定 / 文字の装飾"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "font", "d2-lang", "uml" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

いよいよクラス図の話について書こうと思ったが，調べてるうちに，書体やフォントについて先に片付けておくべきと気づいたので，今回は [D2] における書体とフォント，および文字装飾について整理していく。

## 目次

1. [d2 コマンドのインストール]
2. [先に C4 モデルについて書いておくか]
3. [書体とフォント] ← イマココ
4. [D2 機能を Go ツールに組み込む]（番外編）
5. [D2 コードを Go で組む]（番外編2）

[d2 コマンドのインストール]: {{< ref "/remark/2026/11/d2-lang-and-uml-1.md">}} "D2 言語と UML (1)： d2 コマンドのインストール"
[先に C4 モデルについて書いておくか]: {{< ref "/remark/2026/11/d2-lang-and-uml-2.md">}} "D2 言語と UML (2)： 先に C4 モデルについて書いておくか"
[書体とフォント]: {{< ref "/remark/2026/12/d2-lang-and-uml-3.md">}} "D2 言語と UML (3)： 書体とフォント"
[D2 機能を Go ツールに組み込む]: {{< ref "/golang/d2-lang-and-golang.md" >}} "D2 言語と UML 番外 (1)： D2 機能を Go ツールに組み込む"
[D2 コードを Go で組む]: {{< ref "/golang/d2-lang-and-golang-2.md" >}} "D2 言語と UML 番外 (2)： D2 コードを Go で組む"

## 組込みフォント

[d2][D2] コマンドは [Source Sans Pro][Source Sans] と [Source Code Pro][Source Code] を組込みフォントとして持っている[^s1]。
試しにいくつか打ち出してみよう。

[^s1]: `sketch` モードはまた別の組込みフォントを使うが，今回は割愛する。

{{< fig-img src="./markdown.png" link="./markdown.d2" width="1422" >}}

上の段の2つは markdown テキストをレンダリングしたものである。

```text
text: |md
# This is an H1

This is a paragraph under H1.

## This is an H2

This is a paragraph under H2.

### This is an H3

This is a paragraph under H3.
|

jtext: |md
# 見出し1

これは見出し1の paragraph です。

## 見出し2

これは見出し2の paragraphです。

### 見出し3

これは見出し3の paragraph です。
|
```

[Source Sans Pro][Source Sans] が使われているのがわかると思う。
何故か日本語も出力できるが，これはおそらく OS のシステムフォントで代替しているのであろう。

下の段の2つはソースコードと数式をレンダリングしたものである。

```text
hello: |go
package main

import "fmt"

func main() {
    fmt.Println("Hello, world!")
}
|

formula: |latex
  \lim_{h \rightarrow 0 } \frac{f(x+h)-f(x)}{h}
|
```

ソースコードには等幅フォント（[Source Code Pro][Source Code]）が使われている。
こちらは日本語を混ぜるとコンパイルエラーになった[^ss1]。

[^ss1]: 出力形式を SVG にすると，日本語混じりのソースコードや数式でもエラーにならない。違いがよく分からない。なお，ソースコードや数式以外で `style.font` に `mono` を指定した場合は，出力形式に関わらずコンパイルは通る。うーん，ひょっとしてバグか？

数式のレンダリングには [MathJax] を使っているらしい。
なので，フォントも [MathJax] の既定フォント（TeX フォント）が使われていると思われる。
ソースコードと同じく，こちらも日本語を混ぜるとコンパイルエラーになった。

上の結果を [PDF 形式で出力](./markdown.pdf)してみたが，フォント情報が潰されていて詳細は分からなかった。

{{< fig-img src="./pdf-properties.png" title="ドキュメントのプロパティ" link="./pdf-properties.png" >}}

## フォントの指定

前節の出力例を見ると分かるが，日本語の出力がちょっとおかしい。
数字やアルファベットと仮名・漢字とのバランスが悪いし，見出しが明朝体で本文がゴシック体になっているのも気になる。

[d2][D2] コマンドではコマンドラインでフォントファイルを指定することができる。
こんな感じ。

```bash
d2 --font-regular=/path/to/fonts/BIZUDPGothic-Regular.ttf \
   --font-bold=/path/to/fonts/BIZUDPGothic-Bold.ttf \
   --font-semibold=/path/to/fonts/BIZUDPGothic-Bold.ttf \
   --font-italic=/path/to/fonts/BIZUDPGothic-Regular.ttf \
   markdown.d2 markdown-2.png
```

ここでは [BIZ UD PGothic フォント](https://fonts.google.com/specimen/BIZ+UDPGothic "BIZ UDPGothic - Google Fonts")ファイルをローカルにダウンロードし，そのファイルパスを指定している。
残念ながらフォントはコマンドラインでしか指定できなかった。

結果は以下の通り。

{{< fig-img src="./markdown-2.png" link="./markdown.d2" width="1678" >}}

日本語フォントで統一したことで，かなり改善されたね。
ソースコードや数式に対しては影響がないことも確認してもらいたい。

`--font-regular`, `--font-bold`, `--font-semibold`, `--font-italic` は全て指定する必要がある。
指定しなかったフォントについては，組込みフォントが使われる。

今回指定したフォントを含め，大抵の日本語フォントにはイタリック体や斜体（slant）がない（そもそも日本語の文章で斜体はほとんど使われない）。
さらに [D2] は機械的に斜体にもしてくれないようなので，日本語フォントではイタリック体や斜体は使えないと考えたほうがいいだろう。
この辺は次節で改めて紹介する。

等幅フォントも以下のオプションを使って同じようにコマンドラインで指定できる。

{{< div-gen class="item-list" type="markdown">}}
- `--font-mono`
- `--font-mono-bold`
- `--font-mono-semibold`
- `--font-mono-italic`
{{< /div-gen >}}

今回は試してないが，日本語を混ぜるなら[日本語対応の等幅フォント](https://qiita.com/udoP_/items/286dc6c8ea6ff7845b28 "日本語対応の等幅フォントを集めてみた（コーディング・コンソール向け） #font - Qiita")を指定した方がいいかもしれない。

## 文字の装飾

### 等幅フォント指定

ノードやエッジ[^ne1] に対して明示的に等幅フォントを指定することができる。
こんな感じ。

[^ne1]: ここで言うノードとエッジはグラフ理論で言う頂点（node）とそれらを繋ぐ辺（edge）を指す。

```text
regular: regular style
mono: mono style
mono.style.font: mono

regular -> mono: mono style {
  style: {
    font: mono
  }
}
```

{{< fig-img src="./mono.png" link="./mono.d2" >}}

エッジのラベルと下側のノードのテキストを等幅フォントにしている。
エッジのラベルはイタリック体が維持されている点に注目。

### フォントサイズ指定

フォントサイズを 8～100 の範囲で指定できる。

```text
small.style.font-size: 8
big.style.font-size: 50

small -> big: middle {
  style: {
    font-size: 20
  }
}
```

{{< fig-img src="./font-size.png" link="./font-size.d2" >}}

### 色の指定

文字の色や図形の枠線・背景の色を指定できる。

```text
direction: right
red: {
  style: {
    font-color: red
    stroke: red
	fill: "#f9d0d0"
  }
}
green: {
  style: {
    font-color: green
    stroke: green
	fill: "#d0f9d0"
  }
}

red -> green: blue {
  style: {
    font-color: blue
    stroke: blue
  }
}
```

{{< fig-img src="./color.png" link="./color.d2" width="610" >}}

背景色（`style.fill`）には透過色（`transparent`）も指定できる。

### 太字，イタリック体（斜体），下線

太字，イタリック体（斜体），下線の指定はこんな感じ。

```text
is: italic style {
  style: {
	bold: false
	italic: true
  }
}
sb: bold style {
  style: {
	bold: true
  }
}

is -> sb: underline {
  style: {
	bold: false
	italic: false
	underline: true
  }
}
```

{{< fig-img src="./bold.png" link="./bold.d2" >}}

イタリック体指定（`style.italic`）は太字指定（`style.bold`）と両立せず，太字指定の方が優先されるため，明示的に `style.bold: false` とする。

太字やイタリック体の指定は（組込みまたはコマンドラインで指定した）フォントを切り替えているだけで機械的な変換もしないため，指定とフォントがマッチしていないと正しく表現できない。
また，先に述べたように，大抵の日本語フォントはイタリック体や斜体をサポートしていないため，日本語混じりのドキュメントでは注意が必要である。

UML では，イタリック体や下線に意味があるので，これが自由に使えないのはちょっと厳しいかな。


[Kagi Search]: https://kagi.com/ "Kagi Search - A Premium Search Engine"
[Kagi Translate]: https://translate.kagi.com/ "Kagi Translate"
[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
[GitHub Copilot]: https://github.com/features/copilot "GitHub Copilot · Your AI pair programmer · GitHub"
[Proton Lumo]: https://lumo.proton.me/ "Lumo: Privacy-first AI assistant where chats stay confidential"


[D2]: https://d2lang.com/ "D2: Declarative Diagramming -- A modern language that turns text to diagrams"
[PlantUML]: https://plantuml.com/ "Open-source tool that uses simple textual descriptions to draw beautiful UML diagrams."
[C4 model]: https://c4model.com/ "C4 model"
[ドキュメント]: https://d2lang.com/tour/ "D2 Tour | D2 Documentation"
[MathJax]: https://www.mathjax.org/ "MathJax | Beautiful math in all browsers."
[Source Sans]: https://fonts.adobe.com/fonts/source-sans "Source Sans | Adobe Fonts"
[Source Code]: https://fonts.adobe.com/fonts/source-code-pro "Source Code | Adobe Fonts"
