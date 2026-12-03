+++
title = "画面確認用デバッグ・ページ"
date =  "2020-08-11T10:05:48+09:00"
description = "description"
image = "/images/attention/site.jpg"
tags = ["site", "web"]
pageType = "text"
draft = true

[scripts]
  mathjax = true
  mermaidjs = true
+++

## 見出し2
### 見出し3
#### 見出し4
##### 見出し5
###### 見出し6

## 各部品の表示

通常の \<p\>aragraph[^tn1].

[^tn1]: 脚注。

{{< ruby "それはさておき" >}}閑話休題{{< /ruby >}}

*強調1* **強調2** `Code表示012` ~~打ち消し~~

{{< div-gen class="caution" >}}
!!! caution !!!
{{< /div-gen >}}

1. 番号付きリスト1
    - リンク : [WEB色見本 原色大辞典 - HTMLカラーコード](https://www.colordic.org/)
    - PDF : {{< pdf-file title="CRYPTREC Report 2018: 暗号技術評価委員会報告" link="https://www.cryptrec.go.jp/report/cryptrec-rp-2000-2018.pdf" >}}
2. 番号付きリスト2

箇条書きをクラウド表示↓

- &#x845B; (U+845B)
- &#x845B;&#xE0100; (U+845B U+E0100)
{ .cloud .center .huge }

### 定義リスト

定義1
: 内容1

定義2
: 内容2

### フェンス付きコード・ブロック

```go {hl_lines=[3]}
package main

import "fmt"

func main() {
    fmt.Println("Hello World!")
    fmt.Println("0123456789")
    fmt.Println("abcdefghijklmnopqrstuvwxyz")
    fmt.Println("ABCDEFGHIJKLMNOPQRSTUVWXYZ")
}
```

### 引用

{{< fig-quote type="markdown" title="著作権法" link="https://elaws.e-gov.go.jp/document?lawid=345AC0000000048" >}}
{{% quote %}}著作者は、その著作物の原作品に、又はその著作物の公衆への提供若しくは提示に際し、その実名若しくは変名を著作者名として表示し、又は著作者名を表示しないこととする権利を有する。その著作物を原著作物とする二次的著作物の公衆への提供又は提示に際しての原著作物の著作者名の表示についても、同様とする{{% /quote %}}。
{{< /fig-quote >}}

{{< fig-quote type="markdown" title="September 4th, 2025 - Kagi Summarize goes mobile, Kagi Assistant adds source attribution and study mode" link="https://kagi.com/changelog#8164" lang="en" >}}
More importantly, this technology paves the way down the road for Kagi to share profits with publishers participating in our AI answers. This would happen automatically for all websites, with no deals, no contracts needed.
{{< /fig-quote >}}

### 図表

{{< fig-img src="/images/attention/summer.jpg" title="In the beach" link="/images/attention/summer.jpg" width="640" >}}

YouTube のキャプションは当面，引用形式の表記とする。

{{< fig-youtube id="Yh1_wHdUx3Y" title="Comet NEOWISE from ISS - YouTube" lang="en" >}}

{{< comparable-security-strengths >}}

{{< review-paapi "4621300253" >}} <!-- プログラミング言語Go -->
{{< linkcard "9e8d8f717b1d1d85b0da7f07cb10a83b78d4227f" >}} <!-- プログラミング言語Go リンクカード -->

### 図表＋引用

{{< fig-img-quote src="/images/attention/summer.jpg" title="In the beach | Flickr" link="https://www.flickr.com/photos/spiegel/32118886/" width="640" lang="en" >}}

{{< fig-quote class="nobox" type="markdown" title="MathJax Font Support — MathJax 4.0 documentation" link="https://docs.mathjax.org/en/latest/output/fonts.html" lang="en" >}}
| Font Name | Original Source |
| --- | --- |
| `mathjax-newcm` | Based on New Computer Modern (now the default font) |
| `mathjax-asana` | A version of the Asana-Math font |
| `mathjax-bonum` | A version of the Gyre Bonum font |
| `mathjax-dejavu` | A version of the Gyre DejaVu font |
| `mathjax-fira` | A version of the Fira and Fira-Math fonts |
| `mathjax-modern` | A version of Latin-Modern |
| `mathjax-pagella` | A version of the Gyre Pagella font |
| `mathjax-schola` | A version of the Gyre Schola font |
| `mathjax-stix2` | A version of the STIX2 font |
| `mathjax-termes` | A version of the Gyre Termes font |
| `mathjax-tex` | The original MathJax TeX font |
{{< /fig-quote >}}

### 数式（MathJax）

エネルギーと質量には $E=mc^2$ の関係がある。

エネルギーと質量には $$E=mc^2$$ の関係がある。

\[
C_p[\ce{H2O(l)}] = \pu{75.3 J // mol K}
\]

`<figure>` 要素で囲ってみる。

{{< fig-math >}}
\begin{aligned}
KL(\hat{y} || y) &= \sum_{c=1}^{M}\hat{y}_c \log{\frac{\hat{y}_c}{y_c}} \\
JS(\hat{y} || y) &= \frac{1}{2}\left(KL\left(y||\frac{y+\hat{y}}{2}\right) + KL\left(\hat{y}||\frac{y+\hat{y}}{2}\right)\right)
\end{aligned}
{{< /fig-math >}}

さらに四角で囲ってみる。

{{< fig-math class="box" >}}
\begin{aligned}
KL(\hat{y} || y) &= \sum_{c=1}^{M}\hat{y}_c \log{\frac{\hat{y}_c}{y_c}} \\
JS(\hat{y} || y) &= \frac{1}{2}\left(KL\left(y||\frac{y+\hat{y}}{2}\right) + KL\left(\hat{y}||\frac{y+\hat{y}}{2}\right)\right)
\end{aligned}
{{< /fig-math >}}

### シーケンス図（Mermaid）

{{< fig-mermaid title="カバとカバン" >}}
sequenceDiagram
    カバ->>+カバン: あなた，泳げまして？
    カバン-->>-カバ: いえ
    カバ->>+カバン: 空は飛べるんですの？
    カバン-->>-カバ: いえ
    カバ->>+カバン: じゃあ，足が速いとか？
    カバン-->>-カバ: いえ
    カバ->>カバン: あなた，何にもできないのねぇ
    loop ひとりヘコむ
        カバン->>カバン: ううっ
    end
{{< /fig-mermaid >}}

### フローチャート（Mermaid）

{{< fig-mermaid title="Web of trust" >}}
graph LR
  Alice["Alice's Public Key"]
  Bob["Bob's Public Key"]
  Chris["Chris's Public Key"]

  Alice-- Digital Sign -->Bob
  Alice-. validate! .->Chris
  Alice-. trust .->Bob
  Bob-- Digital Sign -->Alice
  Bob-- Digital Sign -->Chris
  Chris-- Digital Sign -->Bob
{{< /fig-mermaid >}}

### クラス図（Mermaid）

{{< fig-mermaid title="フレンズ" >}}
classDiagram
    friends<|--serval
    friends<|--raccoon
    friends<|--fennec
    serval : +Waai()
    raccoon : +Omakase-nanoda()
    fennec : +Haiyo()
{{< /fig-mermaid >}}

### Git コミット図（Mermaid）

```mermaid
%%{init: { 'gitGraph': {'showCommitLabel': false}} }%%
gitGraph
    commit tag:"v1.0.0" type:REVERSE
    branch featureA
    commit
    checkout main
    branch hotfix
    commit
    commit type: HIGHLIGHT
    checkout main
    merge hotfix
    commit tag:"v1.0.1"
    checkout featureA
    merge hotfix
    commit type: HIGHLIGHT
    checkout main
    merge featureA
    commit tag:"v1.1.0"
```

## アイコン・特殊文字

### CC Licenses

| コードと表示                                                               |
| -------------------------------------------------------------------------- |
| `{{</* cc-syms "cc" "pd" "zero" "by" "sa" "nc" "nc-jp" "nc-eu" "nd" */>}}` |
| {{< cc-syms "cc" "pd" "zero" "by" "sa" "nc" "nc-jp" "nc-eu" "nd" >}}       |

### 各種サービス

| コードと表示                                                                                                                            |
| --------------------------------------------------------------------------------------------------------------------------------------- |
| `{{</* icons "github" "twitter" "twitter-sq" "x-twitter" "x-twitter-sq" "mastodon" "bluesky" "discord" "strava" "medium" "tumblr" "instagram" "flickr" "facebook" "facebook-sq" "linkedin" "pocket" */>}}` |
| {{< icons "github" "twitter" "twitter-sq" "x-twitter" "x-twitter-sq" "mastodon" "bluesky" "discord" "strava" "medium" "tumblr" "instagram" "flickr" "facebook" "facebook-sq" "linkedin" "pocket" >}}      |

### 汎用

| コードと表示                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------------- |
| `{{</* icons "square" "square-check" "settings" "check" "rss" "share" "share-alt" "share-nodes" "email" "pdf" "mglass-key" "css3" "erlang" "golang" "html5" "java" "nodejs" "php" "python" "rust" "swift" */>}}`    |
| {{< icons "square" "square-check" "settings" "check" "rss" "share" "share-alt" "share-nodes" "email" "pdf" "mglass-key" "css3" "erlang" "golang" "html5" "java" "nodejs" "php" "python" "rust" "swift" >}} |


### 拡大・色付け

|                                  コードと表示                                  |
| :----------------------------------------------------------------------------: |
| `{{</* span class="fa-4x" */>}}{{</* cc-syms "cc" "by" */>}}{{</* /span */>}}` |
|        {{< span class="fa-4x" >}}{{< cc-syms "cc" "by" >}}{{< /span >}}        |

|                                       コードと表示                                        |
| :---------------------------------------------------------------------------------------: |
| `{{</* span class="fa-4x  golang-color" */>}}{{</* icons "golang" */>}}{{</* /span */>}}` |
|        {{< span class="fa-4x golang-color" >}}{{< icons "golang" >}}{{< /span >}}         |

### 絵文字

|            字形            | Short Code                       |
| :------------------------: | -------------------------------- |
|   {{< emoji "ゴメン" >}}   | `{{</* emoji "ゴメン" */>}}`     |
|   {{< emoji "ふむむ" >}}   | `{{</* emoji "ふむむ" */>}}`     |
|  {{< emoji "おやすみ" >}}  | `{{</* emoji "おやすみ" */>}}`   |
|    {{< emoji "おこ" >}}    | `{{</* emoji "おこ" */>}}`       |
|  {{< emoji "まじすか" >}}  | `{{</* emoji "まじすか" */>}}`   |
|   {{< emoji "はぁと" >}}   | `{{</* emoji "はぁと" */>}}`     |
|     {{< emoji "星" >}}     | `{{</* emoji "星" */>}}`         |
|    {{< emoji "電球" >}}    | `{{</* emoji "電球" */>}}`       |
|    {{< emoji "音符" >}}    | `{{</* emoji "音符" */>}}`       |
| {{< emoji "キーボード" >}} | `{{</* emoji "キーボード" */>}}` |
|  {{< emoji "はなまる" >}}  | `{{</* emoji "はなまる" */>}}`   |
|  {{< emoji "錠前と鍵" >}}  | `{{</* emoji "錠前と鍵" */>}}`   |
|  {{< emoji "蝶" >}}  | `{{</* emoji "蝶" */>}}`   |
|  {{< emoji "X" >}}  | `{{</* emoji "X" */>}}`   |
|  {{< emoji "雷" >}}  | `{{</* emoji "雷" */>}}`   |
|  {{< emoji "恐怖" >}}  | `{{</* emoji "恐怖" */>}}`   |
|  {{< emoji "がっかり" >}}  | `{{</* emoji "がっかり" */>}}`   |
|  {{< emoji "チェック" >}}  | `{{</* emoji "チェック" */>}}`   |
|  {{< emoji "バツ" >}}  | `{{</* emoji "バツ" */>}}`   |

|                            サイズ                             | コード                                                                      |
| :-----------------------------------------------------------: | --------------------------------------------------------------------------- |
|  {{< span class="mini" >}}{{< emoji "電球" >}}{{< /span >}}   | `{{</* span class="mini" */>}}{{</* emoji "電球" */>}}{{</* /span */>}}`    |
| {{< span class="smaller" >}}{{< emoji "電球" >}}{{< /span >}} | `{{</* span class="smaller" */>}}{{</* emoji "電球" */>}}{{</* /span */>}}` |
|                     {{< emoji "電球" >}}                      | `{{</* emoji "電球" */>}}`                                                  |
| {{< span class="larger" >}}{{< emoji "電球" >}}{{< /span >}}  | `{{</* span class="larger" */>}}{{</* emoji "電球" */>}}{{</* /span */>}}`  |
|  {{< span class="huge" >}}{{< emoji "電球" >}}{{< /span >}}   | `{{</* span class="huge" */>}}{{</* emoji "電球" */>}}{{</* /span */>}}`    |

### 変体仮名

{{< div-box >}}
{{< div-gen >}}
{{< span class="huge" >}}そば → &#x1B05B;&#x1B0A6;&#x3099;{{< /span >}}
{{< /div-gen >}}
{{< div-gen >}}
{{< span class="huge" >}}あかよろし → あ&#x1b019;よろし{{< /span >}}
{{< /div-gen >}}
{{< /div-box >}}

変体仮名の一覧は「[変体仮名一覧]({{< relref "./hentaigana-table.md" >}})」を参照のこと。
<!-- end of file -->
