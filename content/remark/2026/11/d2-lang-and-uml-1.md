+++
title = "D2 言語と UML (1)： d2 コマンドのインストール"
date =  "2026-11-29T17:25:58+09:00"
description = "D2 とは / d2 コマンドのインストール / ちょこっと使ってみる / 基本図形を書き出すだけで終わってしまった"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "tools", "uml", "d2-lang", "helloworld" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

たまに良記事を見かける GIGAZINE から。

- [シンプルな構文で美しい図を自動生成する「D2」が進化、非営利化で独自レイアウトエンジンもオープンソース化](https://gigazine.net/news/20261127-d2/)

これから何回かに分けて D2 言語について，主に UML と絡めて整理していこうと思う。

## 目次

1. [d2 コマンドのインストール] ← イマココ
2. [先に C4 モデルについて書いておくか]
3. [書体とフォント]
4. [D2 機能を Go ツールに組み込む]（番外編）
5. [D2 コードを Go で組む]（番外編2）

[d2 コマンドのインストール]: {{< ref "/remark/2026/11/d2-lang-and-uml-1.md">}} "D2 言語と UML (1)： d2 コマンドのインストール"
[先に C4 モデルについて書いておくか]: {{< ref "/remark/2026/11/d2-lang-and-uml-2.md">}} "D2 言語と UML (2)： 先に C4 モデルについて書いておくか"
[書体とフォント]: {{< ref "/remark/2026/12/d2-lang-and-uml-3.md">}} "D2 言語と UML (3)： 書体とフォント"
[D2 機能を Go ツールに組み込む]: {{< ref "/golang/d2-lang-and-golang.md" >}} "D2 言語と UML 番外 (1)： D2 機能を Go ツールに組み込む"
[D2 コードを Go で組む]: {{< ref "/golang/d2-lang-and-golang-2.md" >}} "D2 言語と UML 番外 (2)： D2 コードを Go で組む"

## D2 とは

[D2] は "Declarative Diagramming" の略だそうで，コンパイラ実装を含むドメイン特化言語（Domain-Specific Language; DSL）の一種である。
説明に "A modern language that turns text to diagrams" とあるように，テキストコードから UML 図などの図を生成することができる。
もっと簡単に言うと [PlantUML] みたいなツールで大体合っている。
[リポジトリ](https://github.com/d2lang/d2 "d2lang/d2: D2 is a modern diagram scripting language that turns text to diagrams. · GitHub")を見るに，実装は [Go] のようだ。
MPL (Mozilla Public License) 2.0 でライセンスされている。

もともとは Terrastruct 社のプロジェクトとして始まったそうなのだが，同社が事業を終了したため，非営利のプロジェクトとして再出発したらしい。

{{< fig-quote type="markdown" title="D2 is non-profit | D2 Documentation" link="https://d2lang.com/blog/d2-non-profit/" lang="en" >}}
Hello, I'm happy to share the news that D2 is now fiscally sponsored by [Hack Club](https://hackclub.com/)!

The project was born and thus far developed as an open-core arm of a for-profit company. The development of open-source D2 was funded by the closed-source IDE (D2 Studio) and proprietary layout algorithm (TALA). The company is shutting down, and D2 will continue as an independent, completely open-source, non-profit project through Hack Club.
{{< /fig-quote >}}

[ドキュメント](https://d2lang.com/tour/intro/ "D2 Tour | D2 Documentation") も充実していて [playground](https://play.d2lang.com "D2 Playground") も用意されているので，簡単に試してみることができる。

## d2 コマンドのインストール

ローカル環境に導入するのであれば GitHub リポジトリの [Releases ページ](https://github.com/d2lang/d2/releases "Releases · d2lang/d2")から最新のバイナリをダウンロードすることができる。
また，以下のインストールスクリプトを使って導入することもできる。

```text {hl_lines=[1 24]}
$ curl -fsSL https://d2lang.com/install.sh | sh -s --
/* installing d2-latest */
log: fetching latest version of d2lang/d2
log: detected latest version: v0.10.0
log: installing standalone release d2-v0.10.0-linux-amd64.tar.gz from github
exec: curl -fL -#o ~/.cache/d2/release/d2-v0.10.0-linux-amd64.tar.gz.inprogress -C- -H 'Accept: application/octet-stream' https://github.com/d2lang/d2/releases/download/v0.10.0/d2-v0.10.0-linux-amd64.tar.gz
######################################################################## 100.0%
exec: mv ~/.cache/d2/release/d2-v0.10.0-linux-amd64.tar.gz.inprogress ~/.cache/d2/release/d2-v0.10.0-linux-amd64.tar.gz
log: verified d2-v0.10.0-linux-amd64.tar.gz (8d0431301a1c2cccb73e4895dc8144113b37fdc56d00c7666f6177b9ec90cd9a)
exec: mkdir -p ../prefix/bin
exec: install ./bin/d2 ../prefix/bin/d2
exec: mkdir -p ../prefix/share/man/man1
exec: install ./man/d2.1 ../prefix/share/man/man1
exec: sh -s -- "$action" "$PREFIX" "$OS" "$INSTALLED_VERSION" "$stage" "$VERSION" "$expected_binary"
/****************************************************************
 * next steps
 ****************************************************************/
log: d2-v0.10.0-linux-amd64 has been successfully installed into ~/.local
log: Rerun this install script with --uninstall to uninstall.
log
log: Run d2 --help for usage.
log: Run man d2 for detailed docs.

$ d2 --version
v0.10.0
```

チェックサムの検証も行っているようだし，こちらの方がオススメである。

## ちょこっと使ってみる

動作確認がてら簡単な図を描いてみる。
まずは `hello.d2` というファイルを作って，以下の内容を記述する。

```text
hello -> world
```

これをコンパイルにかける。

```text
$ d2 hello.d2
```

すると `hello.svg` というファイルが生成される。
内容はこんな感じ。

{{< fig-img src="./hello.png" title="hello world" link="./hello.svg" width="578" >}}

おうふ！ 余白が大きすぎるな。
余白を調整するには，コマンドラインで `--pad` オプションを指定する。
ちょっとだけ余白を残して...

```text
$ d2 --pad=10 hello.d2
```

{{< fig-img src="./hello-b.png" title="hello world" link="./hello-b.svg" >}}

これならいいか。
あるいは `.d2` ファイルのほうで

```text {hl_lines=["1-5"]}
vars: {
  d2-config: {
    pad: 10
  }
}
hello -> world
```

などとする。

出力先のファイルは

```text
$ d2 hello.d2 out.svg
```

のように指定できる。
このとき，出力先ファイルの拡張子でフォーマットを判別しているみたいで，以下のフォーマットに対応している。

| 拡張子 | フォーマット |
|:--- |:--- |
| `.svg` | [SVG](https://d2lang.com/tour/exports/#svg)，アニメーション可 |
| `.png` | [PNG](https://d2lang.com/tour/exports/#png) |
| `.pdf` | [PDF](https://d2lang.com/tour/exports/#pdf) |
| `.pptx` | [Microsoft PowerPoint](https://d2lang.com/tour/exports/#pptx) |
| `.webm` | [WebM](https://d2lang.com/tour/exports/#webm) |
| `.gif` | [GIF](https://d2lang.com/tour/exports/#gif)，アニメーション可|
| `.mp4` | [MP4](https://d2lang.com/tour/exports/#mp4) |
| `.txt` | [ASCII](https://d2lang.com/tour/exports/#ascii) |

また標準入出力として `-` が使える。
たとえば，標準入力から入力して標準出力に PNG フォーマットで出力する場合は，以下のように記述する。

```text
$ echo "x -> y" | d2 --stdout-format=png - - > out.png
```

（`out.png` にリダイレクトしている）

`--watch` (短縮形 `-w`) オプションを指定すると簡易 Web サーバが立ち上がり，ファイルの変更を監視して自動的に再コンパイルしてくれる。

```text
$ d2 -w hello.d2
success: listening on http://127.0.0.1:37221/?token=EX1girGGKeoQRRDkMEzRsKt-MScaC7n-4KsIIf0XAg8
info: compiling hello.d2...
success: successfully compiled hello.d2 to hello.svg in 3.291848ms
...
```

{{< fig-img src="./watch-mode.png" title="watch for changes to input and live reload." link="./watch-mode.png" >}}

日本語の記述も問題ない。

```text
こんにちは -> 世界
```

{{< fig-img src="./helloj.png" title="こんにちは世界" link="./helloj.svg" >}}

矢印を右向きにしたいなら `direction` を使って

```text {hl_lines=[1]}
direction: right
hello -> world
```

{{< fig-img src="./hello-right.png" title="right arrow" link="./hello-right.svg" width="578" >}}

と向きを指定できる。

矢印にラベルを付けることもできる。

```text
direction: right
主語 -> 目的語: 述語
```

{{< fig-img src="./arrow-1.png" title="Triple" link="./arrow-1.svg" width="698" >}}

矢印の種類はこんな感じ。

```text
Object A -- Object B
Object C -> Object D
Object E <- Object F
Object G <-> Object H
```

{{< fig-img src="./arrow-2.png" title="Arrow Types" link="./arrow-2.svg" width="1240" >}}

`->` と `<-` で矢印の向きは変わらんやんけ！ と思うかも知れないが，実はオブジェクトの位置が入れ替わっている。
たとえば

```text
direction: right
Object A -> Object B: right
Object A <- Object B: left
```

{{< fig-img src="./arrow-2b.png" title="Arrow Directions" link="./arrow-2b.svg" width="730" >}}

みたいに書けばテキスト記述と図との対応が分かりやすいかな。

点線にもできる。

```text
direction: right
Object A -> Object B {
  style: {
    stroke-dash: 3
  }
}
```

{{< fig-img src="./arrow-3.png" title="Dotted Arrows" link="./arrow-3.svg" width="664" >}}

点線はアニメーションにできる（SVG または GIF フォーマットのみ）。

```text
vars: {
  d2-config: {
    animate-duration: 100
  }
}
direction: right
Object A -> Object B {
  style.animated: true
}
```

{{< fig-img src="./arrow-3a.gif" title="Animated Dotted Arrows" link="./arrow-3a.svg" >}}

矢印の両端に多重度を付けることもできる。

```text
direction: right
Object A -> Object B {
  source-arrowhead: 1
  target-arrowhead: 0..*
}
```

{{< fig-img src="./arrow-4.png" title="Multiplicity Arrows" link="./arrow-4.svg" width="664" >}}

矢印先端の記号も変更できる。
ちょっとコードが多いよ。

```text
grid-columns: 5
vertical-gap: 60

Object A <-> Object B {
  source-arrowhead: { #default
    shape: triangle
    style.filled: true
  }
  target-arrowhead: {
    shape: triangle
    style.filled: false
  }
}

Object C -> Object D {
  target-arrowhead.shape: arrow
}

Object E <-> Object F {
  source-arrowhead: {
    shape: diamond
    style.filled: true
  }
  target-arrowhead: {
    shape: diamond
    style.filled: false
  }
}

G: Object G
G -> G0 {
  target-arrowhead: {
    shape: circle
    style {
      filled: true
    }
  }
}
G0.style.opacity: 0

H: Object H
H -> H0 {
  target-arrowhead: {
    shape: circle
    style {
      filled: false
    }
  }
}
H0.style.opacity: 0

I: Object I
I -> I0 {
  target-arrowhead: {
    shape: box
    style {
      filled: true
    }
  }
}
I0.style.opacity: 0

J: Object J
J -> J0 {
  target-arrowhead: {
    shape: box
    style {
      filled: false
    }
  }
}
J0.style.opacity: 0

K: Object K
K -> K0 {
  target-arrowhead.shape: cross
}
K0.style.opacity: 0

Object L <-> Object M {
  source-arrowhead.shape: cf-one-required
  target-arrowhead.shape: cf-many-required
}

Object N <-> Object O {
  source-arrowhead.shape: cf-one
  target-arrowhead.shape: cf-many
}
```

{{< fig-img src="./arrow-5.png" title="Custom Arrowheads" link="./arrow-5.svg" width="1416" >}}

目ぼしいものは揃ってる感じかな。

オブジェクトの図形も矩形以外に色々ある。

```text
grid-rows: 5
grid-columns: 4

rectangle {
  shape: rectangle
}
square {
  shape: square
}
page {
  shape: page
}
parallelogram {
  shape: parallelogram
}
document {
  shape: document
}
cylinder {
  shape: cylinder
}
queue {
  shape: queue
}
package {
  shape: package
}
step {
  shape: step
}
callout {
  shape: callout
}
stored_data {
  shape: stored_data
}
person {
  shape: person
}
diamond {
  shape: diamond
}
oval {
  shape: oval
}
circle {
  shape: circle
}
hexagon {
  shape: hexagon
}
cloud {
  shape: cloud
}
c4-person {
  shape: c4-person
}
```

{{< fig-img src="./object-1.png" title="Custom Objects" link="./object-1.svg" width="1498" >}}

図形の角を丸くしたり立体的に見せたりもできる。

```text
grid-rows: 2
grid-columns: 3

border-radius 0 {
  style.border-radius: 0
}

border-radius 10 {
  style.border-radius: 10
}

border-radius 999 {
  style.border-radius: 999
}

shadow style {
  style.shadow: true
}

3D style {
  style.3d: true
}

multiple style {
  style.multiple: true
}
```

{{< fig-img src="./object-2.png" title="Custom Objects with Styles" link="./object-2.svg" width="1180" >}}

## 基本図形を書き出すだけで終わってしまった

[ドキュメント](https://d2lang.com/tour/intro/ "D2 Tour | D2 Documentation")を見ると図形の配置とか色とかかなり細かく指定できるみたい。

次回以降から [D2] でどこまで UML 図を表現できるか調べてみよう。

[Go]: https://go.dev/
[D2]: https://d2lang.com/ "D2: Declarative Diagramming -- A modern language that turns text to diagrams"
[PlantUML]: https://plantuml.com/ "Open-source tool that uses simple textual descriptions to draw beautiful UML diagrams."
