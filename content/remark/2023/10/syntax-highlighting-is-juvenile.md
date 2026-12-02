+++
title = "Syntax Highlighting は子供っぽい？"
date =  "2023-10-17T21:17:59+09:00"
description = "じゃけ Go の Playground は色気が少ないのか？ "
image = "/images/attention/kitten.jpg"
tags = [ "programming", "tools", "syntax-highlight" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
+++

Bluesky で見かけたネタ。

Bluesky 見れない方はゴメンなさい。

{{< fig-quote type="markdown" title="Bluesky post" link="https://bsky.app/profile/yusk.bsky.social/post/3kbtx6mcs522h" lang="en" >}}
高校のジャバのお勉強をしていた娘氏が、「なんでオレが書いたJavaのコードに勝手にいろんな色を付けるんじゃー。子供用かよ！Scratchかよ！！」（英語）みたいな事を言っており、コードがカラフルだとお子様用に見えるって発想はなかったと思うなど。
{{< /fig-quote >}}

へーなるほど，と思ったが，続くスレッドで [golang-nuts](https://groups.google.com/g/golang-nuts "golang-nuts - Google group") における Rob Pike さんの投稿が紹介されてて，曰く

{{< fig-quote type="markdown" title="Go Playground Syntax Highlighting" link="https://groups.google.com/g/golang-nuts/c/hJHCAaiL0so/m/kG3BHV6QFfIJ" lang="en" >}}
Syntax highlighting is juvenile. When I was a child, I was taught
arithmetic using colored rods
(http://en.wikipedia.org/wiki/Cuisenaire_rods). I grew up and today I
use monochromatic numerals.

-rob
{{< /fig-quote >}}

とあって「へー」ボタンを連打してしまった。
じゃけ [Go の Playground](https://go.dev/play/ "Go Playground - The Go Programming Language") は色気が少ないのか？ 納得したわ。
まぁ syntax highlighting 機能を付けたら付けたで人によって好みが激しく分かれるからなぁ。

Go 言語オタクの間では有名な話？ ちなみに私は色付きが好きっス。
お子ちゃまですから（笑）

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, 世界")
}
```

ヤマなし，オチなし，意味なし。
とっぴんぱらりのぷぅ

## 参考図書

{{% review-paapi "4621300253" %}} <!-- プログラミング言語Go -->
{{% review-paapi "4814400047" %}} <!-- 初めてのGo言語 -->
{{% review-paapi "B0CFL1DK8Q" %}} <!-- Go言語 100Tips -->
