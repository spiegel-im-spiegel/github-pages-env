+++
title = "Google 検索が許されるのは小学生までだよねー（笑）"
date =  "2026-12-28T14:01:40+09:00"
description = "もちろん，タイトルは釣りです"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "artificial-intelligence", "tools", "search", "google", "kagi", "web" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

（もちろん，タイトルは釣りです）

今回は [yomoyomo さんの記事]で紹介されていたこちら：

- [Just the Links: Giving You Control Over AI Overviews](https://www.eff.org/deeplinks/2026/12/just-links-giving-you-control-over-ai-overviews)

この記事で紹介されているブラウザ拡張 "[Just the Links]" は GitHub にてコードが公開されている。

- [GitHub - EFForg/just-the-links: Just the Links – EFF's AI Overview Blocker](https://github.com/EFForg/just-the-links)

これは Google と Bing の検索結果の目立つ部分に表示される AI 要約を非表示にするものらしい。
EFF の言い分はこうだ：

{{< fig-quote type="markdown" title="Just the Links: Giving You Control Over AI Overviews" link="https://www.eff.org/deeplinks/2026/12/just-links-giving-you-control-over-ai-overviews" lang="en" >}}
Our goal is to provide the set-and-forget AI summary setting without otherwise disrupting how you use search. By using EFF’s new Just the Links tool, you’ll have search without AI Overviews as your new default, and you can easily toggle it on and off in the extension popup from your browser toolbar.
{{< /fig-quote >}}

もちろん EFF は検索サービスに他の[選択肢がある](https://www.eff.org/pages/i-want-opt-out-software-made-big-tech#:~:text=Web%20Search "Web Search -- How to Opt Out of Software Made by Big Tech | Electronic Frontier Foundation")ことも知っている。

{{< fig-quote type="markdown" title="Just the Links: Giving You Control Over AI Overviews" link="https://www.eff.org/deeplinks/2026/12/just-links-giving-you-control-over-ai-overviews" lang="en" >}}
Unfortunately, it’s not easy to totally quit the providers of +95% of search, and the decision isn't always up to us as individuals. To give communities and institutions a choice as well, Just the Links can be installed on managed devices with [specific settings](https://www.eff.org/pages/just-links#h4smx95cgkh1vcfjv91iggpu5ktdkr) to prevent the welcome page from opening or disable the toggle to turn AI Overviews back on. [Libraries and schools](https://www.eff.org/deeplinks/2026/11/google-forcing-ai-students-bs) no longer need to hack together their own solution while [switching to an alternative that respects their choices](https://www.thecityreporter.nyc/2026/12/07/google-classroom-public-schools-mamdani-kamar-samuels-technology/).
{{< /fig-quote >}}

"[Just the Links]" を自身の環境を整えるまでの繋ぎとして使うならアリだと思う。
でも「[お前を消す方法](https://ja.wikipedia.org/wiki/%E3%81%8A%E5%89%8D%E3%82%92%E6%B6%88%E3%81%99%E6%96%B9%E6%B3%95 "お前を消す方法 - Wikipedia")」として安直に利用するのはどうなんだろう。
広告ブロッカーのようにユーザ側の[自衛手段]({{< ref "/remark/2022/12/ad-blocker.md" >}} "米国 FBI は広告ブロッカーを推奨している？")として使うのとはちょっと違うと思うのだ。

私は Google 検索サービスはほぼ使ってないが AI 要約自体は頻繁に利用している。
というか，しょっちゅう [Kagi Assistant] に検索や指定ページの要約を頼んでいる。
AI に検索させることのメリットは，ユーザとの間の文脈を保ったまま，情報の絞り込みや関連情報の追加検索ができることだ。
しかも大抵の場合，私が自力で検索窓から検索するより上手い。

と考えるなら，ただの検索結果に AI 要約を混ぜるのは筋が悪いし，ましてや [AI 要約に広告を混ぜる](https://gigazine.net/news/20261223-google-ai-overview-ad-business/ "Googleが広告クリック率の向上を目指し「AIによる概要」の広告配置をテスト中 - GIGAZINE")とか馬鹿の所業と言う他ない。
そりゃあ，ブロックされちゃうよ（笑） Google にとって広告は呪いみたいなものなんだろうねぇ。

yomoyomo さんは

{{< fig-quote type="markdown" title="電子フロンティア財団による「検索結果からAI要約を排除する」ブラウザ拡張 - YAMDAS現更新履歴" link="https://yamdas.hatenablog.com/entry/20261228/just-the-links" >}}
[AIモードはユーザーの好奇心を殺す](https://yamdas.hatenablog.com/entry/20260727/ai-google-kills-curiosity)という危惧もあるが、現に AI 要約のために検索サイトからのアクセス流入が確実に大きく減っているというのもよく言われることである。
{{< /fig-quote >}}

と指摘されているが，好奇心に関しては，私に言わせれば因果関係が逆である。

{{< fig-quote type="markdown" title="「ぶっちゃけ，大体 Google のせい」。" link="/remark/2026/07/it-turns-out-that-this-is-largely-googles-fault/" >}}
好奇心の種はどこにでも転がっている。
[お散歩カメラ]({{< rlnk "/tags/osanpo-camera/" >}})で無駄に多くシャッターを切る私が断言しよう。
それを上手く拾って育てられるかどうかは，その人の感受性によると思う。
感受性は忙殺される日常や不安で満ちる現在と未来では育たない。

AI が人の好奇心を削ぐのではなく，縮退してしまった好奇心を AI が暴き立てているのである。
{{< /fig-quote >}}

AI はうまく使えば便利な道具である。
ソフトウェア開発には最早欠かせないし，ゲーム開発でも

{{< fig-quote type="markdown" title="「大阪ゲームダンジョン2」，作り手たちの年末。Nextフェス中止に悩む人，むしろ好機と見る人。東京の出展枠争いから，3日前に作り始めたゲーム，知事への感謝まで" link="https://www.4gamer.net/games/070/G107048/20261228001/" >}}
立ち絵の原画やシナリオの芯はプロが手がけ，翻訳にAIを組み込んで費用を約10分の1に抑えた会社もあれば，デザイナーがいないので絵柄の部分をAIで補う学生チームもある。iPhoneを仕込んだ手作りの銃を持ち込んだ技術者もいた。自分の計算ミスをAIに探させて，長年うまくいかなかった仕組みをようやく実用レベルにしたという。
{{< /fig-quote >}}

なんてな記事もある。
もう生成 AI の是非を論じる季節ではなく，より上手く使うにはどうすればいいか，あるいはどうやってダークパターンを排除していくか，という段階であろう。

というわけで，来年出る翻訳本『[エンシット化](https://book.impress.co.jp/books/1125101066 "Enshittification エンシット化 なぜ、サービスやプラットフォームがクソの山になるのか - インプレスブックス")』は楽しみにしている。
PDF 版が買えるといいな。

EFF は最後に，以下のように締めている。

{{< fig-quote type="markdown" title="Just the Links: Giving You Control Over AI Overviews" link="https://www.eff.org/deeplinks/2026/12/just-links-giving-you-control-over-ai-overviews" lang="en" >}}
Policymakers should move forward [strong antitrust](https://www.eff.org/deeplinks/2026/11/google-summaries-arent-about-ai-theyre-about-lock) and [interoperability](https://www.eff.org/wp/interoperability-and-privacy) protections so that all users have more search alternatives, and nobody feels locked into using an unpleasant default just so they can get the online information they need. Until then, installing and sharing Just the Links will give you the added control you deserve.
{{< /fig-quote >}}

これが一番言いたいことなんだろう。

私は「検索はもう無料ではない」と割り切って [Kagi 検索サービス][Kagi Search]にお金を払っているが，最近[ユーザ登録なしで50回無料で試せる](https://kagi.com/changelog#ccfd48e2-7c5e-4f79-b0d8-65fb92265a11 "Your friends and family can finally try Kagi")ようになったらしい。
興味のある方は是非どうぞ。

{{< div-gen class="center" type="markdown" >}}
**[Kagi 検索][Kagi Search]はいいぞ！**

[Kagi Search]: https://kagi.com/ "Kagi Search - A Premium Search Engine"
{{< /div-gen >}}

[Kagi Search]: https://kagi.com/ "Kagi Search - A Premium Search Engine"
[Kagi Translate]: https://translate.kagi.com/ "Kagi Translate"
[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
[yomoyomo さんの記事]: https://yamdas.hatenablog.com/entry/20261228/just-the-links "電子フロンティア財団による「検索結果からAI要約を排除する」ブラウザ拡張 - YAMDAS現更新履歴"
[Just the Links]: https://www.eff.org/pages/just-links "Just the Links – EFF's AI Overview Blocker | Electronic Frontier Foundation"

## 参考

{{< linkcard "a3a6d3009a3d2b208c80dbb543fb2c41ff35d330" >}} <!-- Enshittification エンシット化 メタクソ化 Cory Doctorow -->
