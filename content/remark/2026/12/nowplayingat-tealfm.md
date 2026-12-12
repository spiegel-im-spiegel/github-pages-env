+++
title = "teal.fm と「なうぷれあっと」をつないでみた"
date =  "2026-12-11T16:03:08+09:00"
description = "音楽再生アプリ → teal.fm → なうぷれあっと と再生データを伝達する。"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "music", "atproto", "bluesky", "tools", "k-tai", "android" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

以前 [Last.fm] の音楽再生データを「[なうぷれあっと]」に送って Bluesky に自動投稿する[記事]({{< ref "/remark/2026/06/nowplaying-on-atprotocol.md" >}} "「なうぷれあっと」を試す")を書いたが，今月に入って [Last.fm] が scrobbling 以外の API を使用する際の API キーが有料（Pro サブスクリプション契約が必要）になったらしい。

- [API keys will require Pro from 1st December](https://support.last.fm/t/api-keys-will-require-pro-from-1st-december/121030) : API 有料化のお知らせ
- [API Update: Pro will not be required to use scrobbling methods](https://support.last.fm/t/api-update-pro-will-not-be-required-to-use-scrobbling-methods/121188) : scrobbling 関連 API は例外にするお知らせ
- [Last.fm APIの有料化――APIの公共性はAIスクレイピングによって失われるのか｜DopingConsomme](https://note.com/dopingconsomme/n/n570274f5fd2f) : 日本語の解説記事

これを受けて「[なうぷれあっと]」は再生データ取得のソースを変更したようだ。

{{< fig-gen >}}
<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:uixgxpiqf4i63p6rgpu7ytmx/app.bsky.feed.post/3n3yg5t3dme2s" data-bluesky-cid="bafyreibq7d7y7hazmywoah2qgmeuraavc5ey372qudsqk6ujm4yqg4xchi" data-bluesky-embed-color-mode="system"><p lang="ja">💿なうぷれあっと アップデート完了！
Last.fmのAPI有料化に伴い、楽曲取り込み方式を全面的に見直しました
全員に再サインインが必要になります、ご了承ください
https://nowplayingat.suibari.com/

楽曲取り込みはWeb Scrobbler, Navidrome等, teal.fmに対応しています
これらのいずれかで楽曲取り込みを行えば、従来通りBluesky自動投稿できます！

わからないことがあればお気軽にどうぞ！<br><br><a href="https://bsky.app/profile/did:plc:uixgxpiqf4i63p6rgpu7ytmx/post/3n3yg5t3dme2s?ref_src=embed">[image or embed]</a></p>&mdash; すいばり (<a href="https://bsky.app/profile/did:plc:uixgxpiqf4i63p6rgpu7ytmx?ref_src=embed">@suibari.com</a>) <a href="https://bsky.app/profile/did:plc:uixgxpiqf4i63p6rgpu7ytmx/post/3n3yg5t3dme2s?ref_src=embed">2026年12月6日 17:38</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>
{{< /fig-gen >}}

わっ，知らんツール？ サービス？ ばっかりやんけ。
しょうがないので [Kagi Assistant] の助けを借りて調べてみた。

{{< div-ai type="markdown" >}}
| 名前 | 何をするものか | Last.fm以外への送信 | 向いているケース |
|---|---|---|---|
| **Web Scrobbler** | ブラウザーで再生中の音楽を記録する拡張機能です | ListenBrainz，Libre.fm，Maloja，Pleromaなどに対応しています | ブラウザー上の音楽を手軽に記録したい場合です |
| **Multi-Scrobbler** | さまざまな再生元から曲情報を集め，複数の記録先へ中継するセルフホスト型ツールです | ListenBrainz，teal.fmなど複数の送信先を組み合わせられます | 複数の再生元・送信先をまとめたい場合や，Navidromeなどの送信先を切り替えたい場合です |
| **Navidrome** | 自分の音楽ライブラリーを配信する音楽サーバーです | ListenBrainzへ直接送信できます。互換サーバー向けのURL設定もあります | Navidromeで再生した曲を記録したい場合です |
| **teal.fm** | Blueskyと同じAT Protocol上のアカウントに聴取履歴を保存し，閲覧・共有するサービスです | Multi-Scrobblerなど，別のトラッカーから送信します | Last.fmとは別の履歴置き場や，公開・共有できる音楽プロフィールを試したい場合です |
{{< /div-ai >}}

ブラウザで音楽を聴くことは殆どないので Web Scrobbler は却下。
セルフホスト型は自宅サーバをあまり外に晒したくない（権限管理が面倒くさい）ので遠慮したいところ。
要は [teal.fm] へ直接的または間接的に再生データを送信できればいいんだよな[^t1]。

[^t1]: 厳密には「[なうぷれあっと]」は再生データの読み書きに [teal.fm] と同一の Lexicon (`fm.teal.feed.play`) を用いており，再生データを送る側も同じ Lexicon を用いていれば「[なうぷれあっと]」と [teal.fm] と双方に互換性を保てるようになっている。

{{< fig-img src="./setting-nowplayingat.png" title="設定 | なうぷれあっと" link="https://nowplayingat.suibari.com/" >}}

そこで，対象範囲を Android に絞って音楽再生アプリの再生データを [teal.fm] へ送る方法がないか [Kagi Assistant] に訊いてみたら [Pano Scrobbler] を勧められた[^i1]。

[^i1]: 参考として iPhone/iPad ではどうなん？ と訊いてみたら，音楽再生アプリを Apple Music に限定するなら色々あると言われた。ただし，再生データの送信先は Last.fm/Libre.fm か ListenBrainz ばかりで [teal.fm] に対応するアプリは見つけられなかったようだ。私は iPhone/iPad は持ってないので，これ以上深くは調べてない。

{{< div-ai type="markdown" >}}
今回の前提なら，Multi-Scrobblerを挟まず，Pano Scrobblerをteal.fmの送信先として設定するのが最もシンプルです。

Pano ScrobblerのAndroid版はteal.fmへのscrobbleに対応しており，最新のリリースノートにも「Supports teal.fm」とあります。teal.fm側も，記録はトラッカーがBlueskyと同じAtmosphereアカウントに書き込み，teal.fmがそれを読み取る仕組みと説明しています。

**設定するときの要点**

- **Pano Scrobblerは4.48以降を使ってください。** 4.48のリリースノートにteal.fm対応が記載されています。
- Pano Scrobblerでteal.fmを送信先に追加します。teal.fm対応の実装は**App Passwordを使ったログイン**方式です。Blueskyの通常のパスワードではなく，専用のApp Passwordを使う構成です。
- teal.fm用の記録は公開されます。teal.fmおよびMulti-Scrobblerの説明では，AT Protocol上の聴取記録は公開される扱いです。
{{< /div-ai >}}

[Pano Scrobbler] との間で MediaSession をやりとりしていれば，音楽再生アプリはなんでもいいらしい。
私は [Onkyo HF Player] を使ってるので，これと [Pano Scrobbler] を組み合わせられるか，とりあえずインストールして試してみた。

{{< fig-img src="./pano-scrobbler-1.png" title="Pano Scrobbler (1)" link="./pano-scrobbler-1.png" >}}

おおっ。ちゃんと [teal.fm] がある。
Pleroma にも対応してるんだな。
「ListenBrainz系のインスタンス」にも接続できるということは，直接「[なうぷれあっと]」に再生データを送れるのか？ まぁ，今回は [teal.fm] へ接続するということで。

{{< fig-img src="./pano-scrobbler-2.png" title="Pano Scrobbler (2)" link="./pano-scrobbler-2.png" >}}

AI が指摘した通り，認証は OAuth ではなく App Password を使うようだ。
あらかじめ [Pano Scrobbler] 用の App Password を生成しておいてよかった。

設定の「Scrobble対象」で音楽再生プレイヤーを選択するが [HF Player][Onkyo HF Player] も選択可能だった。
すべて設定した後，とりあえず [HF Player][Onkyo HF Player] で曲を鳴らしてみる。

{{< fig-img src="./teal-fm.png" title="teal.fm" link="https://teal.fm/profile/baldanders.info" lang="en" width="1034" >}}

おー。
ちゃんと [teal.fm] に再生情報が入ってるな。

{{< fig-img src="./nowplayingat.png" title="なうぷれあっと" link="https://nowplayingat.suibari.com/profile/did:plc:w7fwp2mtlaaffnx42wsc76wt" lang="en" width="891" >}}

[なうぷれあっと]側も問題なさそうだ。

[Pano Scrobbler] は同時に [Last.fm]/Libre.fm や ListenBrainz に対しても再生情報を送れる。
Pleroma や Last.fm/ListenBrainz 互換サービスにも送れるみたいだし，Android 端末は [Pano Scrobbler] があれば用が足りるんじゃないか？

これでしばらく様子を見ることにしよう。

今回の作業の内容を簡単に図にしてみた。
参考にどうぞ。

{{< fig-img src="./scrobbling.svg" title="Scrobbling サービスとアプリの構成" link="./scrobbling.svg" lang="en" >}}

ソースコードは[こちら](./scrobbling.d2)。

## ブックマーク

- [なうぷれあっと とは | 聴いた音楽を Bluesky の会話に](https://nowplayingat.suibari.com/about)

[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
[なうぷれあっと]: https://nowplayingat.suibari.com/ "なうぷれあっと"
[atproto]: https://atproto.com/ "The AT Protocol"
[Rocksky]: https://rocksky.app/ "Rocksky"
[Last.fm]: https://www.last.fm/ "Last.fm | Play music, find songs, and discover artists"
[Onkyo HF Player]: https://play.google.com/store/apps/details?id=com.onkyo.jp.musicplayer "Onkyo HF Player - Apps on Google Play"
[Spotify]: https://open.spotify.com "Spotify - Web Player: Music for everyone"
[teal.fm]: https://teal.fm/ "teal.fm - Your music journey, beautifully tracked"
[Pano Scrobbler]: https://kawaiidango.github.io/pano-scrobbler/ "Pano Scrobbler | For Windows, Linux & Android"
<!-- eof -->
