+++
title = "“Gopher at Mastodon”"
date =  "2022-11-21T20:27:38+09:00"
description = "Twitter の避難場所として使うのはもったいない"
image = "/images/attention/kitten.jpg"
tags = [ "golang", "mastodon" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
+++

ここのところ Mastodon の話ばっかりでゴメンペコン。
今回はただの覚え書きっス。

Mastodon...ていうか Fediverse ？ の中の Gopher なアカウントにはどんなのがあるかなぁ，と思って。
とりあえず軽くググってみたら

- [Gopher at Mastodon : golang](https://www.reddit.com/r/golang/comments/ysch2n/gopher_at_mastodon/)

というページがあった。

最初の方に [`@robpike@inuh.net`](https://inuh.net/@robpike) とか [`@mattn@mstdn.jp`](https://mstdn.jp/@mattn) とか [`@hajimehoshi@mstdn.jp`](https://mstdn.jp/@hajimehoshi) とかおられるな。
おおっ， [`@TinyGo@mastodon.social`](https://mastodon.social/@TinyGo) とかもある。

Mastodon 上で `#golang` タグの検索結果を起点に眺めてみると（随時更新）

- [`@golang_discussions@mastodon.social`](https://mastodon.social/@golang_discussions) : Golang Weekly のボット
- [`@tenntenn@mstdn.jp`](https://mstdn.jp/@tenntenn)
- [`@_syumai@mstdn.jp`](https://mstdn.jp/@_syumai)
- [`@nobishii@mstdn.jp`](https://mstdn.jp/@nobishii)
- [`@sago35@social.tinygo.org`](https://social.tinygo.org/@sago35)

とかいったあたりもお見かけしたので follow 申請してみた。
ほかに「こんなアカウントあるよ」とか「わしもおるで」みたいなのがありましたら教えてください。

最近，ちょっと気が変わって

{{< fig-gen >}}
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">Mastodon用のshareボタンを設置した話を追記。2017年当時は「どうせ昔のTwitterクローンみたいにすぐ消えるんでしょ」と思ってたし実際いくつかのインスタンスは閉鎖したみたいだが，5年間しぶとく生き残ってるものも結構あるし「遊び場」と割り切ればいいかと思い直している <a href="https://t.co/6fEc2q9uEx">https://t.co/6fEc2q9uEx</a></p>&mdash; Der Spiegel 🪞 im Spiegel 🪞 (@spiegel_2007) <a href="https://twitter.com/spiegel_2007/status/1594292446904492033?ref_src=twsrc%5Etfw">November 20, 2022</a></blockquote>
{{< /fig-gen >}}

とか考えはじめている。
Twitter の避難場所として使うのはもったいないように思うのだ。
遊び場として使うなら何かテーマを決めたいところだが，これといって思いつかないので，とりあえず Go 関連の情報を収集するところから始めてみようかな，と。

まじで `golang.social` みたいなサーバがあれば引っ越すよ[^m1]，多分。

[^m1]: Mastodon には別のサーバにアカウントを引っ越す機能があるらしい。試したことはないが。

{{< div-box type="markdown" >}}
**【追記 2022-11-22】** [Golang Weekly](https://mastodon.social/@golang_discussions "Golang Weekly (@golang_discussions@mastodon.social) - Mastodon") より；

以下のリポジトリでプログラミング言語ごとに Mastodon ユーザのリスト（CSV 形式）を公開指定している。

- [przemekperon/mastodon-it-lists: List of Mastodon users that talk about programming](https://github.com/przemekperon/mastodon-it-lists)

Go 関連ユーザのリストもある。
TinyGo のサーバ（[`social.tinygo.org`](https://social.tinygo.org/)）があるんだな。
{{< /div-box >}}

## ブックマーク

- [【マストドン・Misskeyなど】SNS連合『Fediverse』の遊び方 - DLチャンネル みんなで作る二次元情報サイト！](https://ch.dlsite.com/matome/227051)
- [Go-Fed](https://go-fed.org/)
- [Golang ActitvityPub · GitHub](https://github.com/go-ap)
- [mattn/go-mastodon: mastodon client for golang](https://github.com/mattn/go-mastodon)

## 参考

{{% review-paapi "B09C2XBC2F" %}} <!-- Golang Tシャツ -->
