+++
title = "当ブログは人間が書いています"
date =  "2026-12-21T21:51:45+09:00"
description = "当ブログは人間が書いています / 十分に高度な AI は，人間と区別できない / 高度なオウム返し"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "artificial-intelligence", "engineering", "blog", "media", "web" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

## 当ブログは人間が書いています

今回は久しぶりに yomoyomo さんのブログ記事を起点にしよう。

- [ベスト・オブ・2026――今年のWirelessWire連載、そしていずれ来るその終焉について #2026AC2026 - YAMDAS現更新履歴](https://yamdas.hatenablog.com/entry/20261221/best-of-2026)

この記事の初っ端に

{{< fig-quote type="markdown" title="ベスト・オブ・2026――今年のWirelessWire連載、そしていずれ来るその終焉について" link="https://yamdas.hatenablog.com/entry/20261221/best-of-2026" >}}
以前、香月啓佑さんに「あの連載って何割くらい AI が書いてます？」と聞かれて絶句したことがある。そして、反射的に「100％自分で書いてるよ！」と啖呵を切りそうになったが、実際はそんな単純な話ではない。
{{< /fig-quote >}}

とか書かれていて，昼飯吹きそうになった（笑） いや，笑いごっちゃないだろうけど。

ちなみにこのブログもほぼ 100% 私（人間）が書いています。
「ほぼ」というのは slug とか校正とかタグ提案とかコミットメッセージは AI (GitHub Copilot) にやらせているから。
たまにタイトルに困って（あらすじを含めて指示して） AI に考えさせることもある。
あと AI 出力を引用っぽく載せることもある。

そうそう。
英語圏の記事の翻訳や要約も AI にやってもらってるけど，私は英語不得手で AI 翻訳が妥当かどうかの判断が難しいので，引用するときは原文（英文）を示すようにしている。

随分前，多分 GitHub Copilot がエージェント機能を搭載したあたりで，AI に概要を与えて記事を書かせてみたことがあるのだが，出来上がった文章を見て「論文か！」とモニタにツッコミを入れて全ボツにした。
今なら文体はもう少しマシになるかもしれないが，そもそも私が思ってもいないようなことを書くので「ブログは自分で書かなきゃ」と改めて思った次第である。

## AI が書いた文章は，既に人類を凌駕している？

AI による出力トークン数は，既に人間がデジタル媒体に書いた文章のトークン数を遥かに凌駕しているのではないか，という推測がある。

{{< fig-quote type="markdown" title="SID: AI Is Outwriting Humans" link="https://www.sid.ai/research/llm-output-vs-human-text" lang="en" >}}
We present evidence suggesting that, as of December 2026, LLMs will have likely generated 1.7x as many output tokens as humans have written across all digital sources, e.g. the indexed public web, private messages and emails, local documents and cloud files. Put differently, we estimate that LLMs generated an indexed public web worth of output tokens every 15 days in 2026.
{{< /fig-quote >}}

15日間でインデックス化された公開 Web 全体の文章に匹敵する量のトークンを生成した，という推計は凄いな。
Web に AI が生成したコンテンツが溢れると[モデル崩壊を起こす]({{< ref "/remark/2024/04/model-collapse.md">}} "自家中毒を起こす AI と SF に取り憑かれたビッグテック")という話はどこに行ったのかね（笑）

## 十分に高度な AI は，人間と区別できない

これは [mochott のほうに書いた](https://mochott.site/baldanders.info/3n4vyvev74k23 "AI でブログは「さらに」死ぬか？ | mochott")のだが，おそらく世界で最も利用されているデータベース管理ライブラリである SQLite の作者へのインタビューをまとめた記事がある。

- [The Last Human Release of SQLite | HackerNoon](https://hackernoon.com/the-last-human-release-of-sqlite)

SQLite 自体は（誰も権利を主張できない）パブリックドメインで公開されているが，パブリックドメインの状態を維持し証明する仕事を有料で行うというユニークなマネタイズになっている。

この「パブリックドメインであること」を証明する宣誓供述書に以下の記述が加わったそうだ。

{{< fig-quote type="markdown" title="The Last Human Release of SQLite" link="https://hackernoon.com/the-last-human-release-of-sqlite" lang="en" >}}
And the public-domain promise, guarded for twenty-five years with signed affidavits in a fire-safe, now has a new chapter. "We are operating under the assumption that agentic code is public domain," Hipp says. "That's untested legal ground; that's what we're going with."
{{< /fig-quote >}}

AI によるコード出力をパブリックドメインとみなすというのは面白い試みである。
法的にはどうか知らないが。

さらに Hipp 氏はこう続ける。

{{< fig-quote type="markdown" title="The Last Human Release of SQLite" link="https://hackernoon.com/the-last-human-release-of-sqlite" lang="en" >}}
"You cannot tell which part is written by us and which part is written by the agents. If you can tell, then we have not done it right."
{{< /fig-quote >}}

裏を返せば，こう言えるほど AI は高度になったと言えるかもしれない。
少なくとも世の中の仕事で書くコードは，今はほとんど AI が書いてるんじゃないだろうか。
そして「人間が書いたか or AI が書いたか」をプログラマはもはや気にしてない気がする。
せいぜいク◯コードが含まれていた場合に「これだから AI は！」と責任転嫁して愚痴を言うくらいだろう。
最終的にコードの責任を取るのは（機械ではなく）人間なのにね。

私はこのブログのタグ集計を行う専用ツールを[自作して公開](https://github.com/spiegel-im-spiegel/tagtools "spiegel-im-spiegel/tagtools: A small CLI toolset for Hugo tag metadata")しているが（AI にタグの候補を挙げさせる際の参考資料にするため），プログラムコードに関しては1文字も関与してない。
AI エージェントに要求仕様だけ与えて設計からコーディング・テストまで全部任せた。
自分専用ツールだからここまで任せられたというのもあるが，同年代のシニアエンジニアの話を聞くと，仕事ではほとんどコードを書かないので，いざ自力でコードを書こうとしてもどうやったか忘れてしまった，みたいなことを言っている。
私はこの話を聞いて，趣味のコードは半分くらい自力で書くようになった。
「手技が錆びるのは勿体ない」という貧乏くさい理由からだが（笑）

まぁ，プログラムコードですらこうなのだから，文章などのコンテンツは言わずもがなだろう。
AI 出力が人間のそれを凌駕してるというのも納得だし，ライターさんが同業者に「何割くらい AI が書いてるの？」と聞くのも無理からぬ話だろう。

AI はゼロから創作しているわけではなく，それがどれだけ巧妙であろうと，世の中に出回っている知識を模倣しているだけである。
よく耳にする「AI 臭い」作品というのは，見知らぬ誰かの表現の模倣かもしれない。
なので「AI 臭い」という評価を垂れ流すのは筋が悪いと思ってしまう。
AI の使い方が下手くそだな，という感想にはなるかもしれないが（笑）

## 高度なオウム返し

Mastodon の TL で見かけたのだが

{{< fig-quote class="nobox" >}}
<iframe src="https://fedibird.com/@noellabo/117822182555328596/embed" class="mastodon-embed" style="max-width: 100%; border: 0" width="400" allowfullscreen="allowfullscreen"></iframe><script src="https://fedibird.com/embed.js" async="async"></script>
{{< /fig-quote >}}

みたいな話があるらしい。

AI に丸投げな運用の是非はともかく，その「感想」に人間は関与してないよね。
それって意味があるのか，と素朴に思ってしまった。
いや spam としてならあるか？ だからサイレンス措置なんだろうけど。

AI の感想というのは「[ネタバレが激しすぎる RPG](https://www.freem.ne.jp/win/game/30422 "ネタバレが激しすぎるＲＰＧ―最後の敵の正体は勇者の父―：無料ゲーム配信中！ [ふりーむ！]")」に出てくるテレーゼ・マトハズレイのセリフみたいなもんで，意味があることを言ってそうで，まるで中身のないものに見える。
人工無脳にオウム返しさせるのと何が違うんだい？

そういえば

- [私たちは思うほど個性的ではない？ AIクローンが突きつける問い](https://ascii.jp/elem/000/004/460/4460842/)

という記事があって，導入部分の

{{< fig-quote type="markdown" title="私たちは思うほど個性的ではない？ AIクローンが突きつける問い" link="https://ascii.jp/elem/000/004/460/4460842/" >}}
医師や消費者の「AIクローン」を作り、企業に有料で提供するスタートアップが急成長している。売り物は、一人ひとりの考え方の再現だ。だが一部の研究では、本人に話を聞かず、性別や職業などの基本情報だけを与えたAIでも、精度はさほど変わらなかった。
{{< /fig-quote >}}

という文章に笑ってしまった。
Donald E. Knuth 博士も

{{< fig-quote type="markdown" title="Donald Knuth, Near The End" link="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end" lang="en" >}}
“Maybe intelligence is only a matter of knowing so many things . . . It is more a matter of scale than people like me thought it was.”
{{< /fig-quote >}}

とおっしゃっていたそうで，そもそも人間の知性とか知能とかいったものに（AI の高度なオウム返し以上の）大した意味はないのかもしれないが。

それはともかく，オウム返しではない「人間が出力したもの」が今後レアになるというのであれば，ここのブログもレアなサイトとして売り出せるかもしれない（笑）

## ブックマーク

- [AI に関する四方山話]({{< relref "./ai-musings.md">}})
