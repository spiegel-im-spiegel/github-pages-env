+++
title = "AI に関する四方山話"
date =  "2026-12-10T10:27:22+09:00"
description = "「危機に対応する」のではなく「危機が訪れる前に備える」 / AI による “The Art of Computer Programming” のレビュー"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "artificial-intelligence", "cryptography", "security", "risk", "management", "math", "programming" ]
pageType = "text"
draft = false

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

## 「危機に対応する」のではなく「危機が訪れる前に備える」 {#crypto}

最初は Bruce Schneier さんのエッセイから。

- [AI's Cryptography Breakthroughs Present a Danger—and an Opportunity - Schneier on Security](https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html)

これは The Guardian に 2026-12-08 付けで掲載された[同名記事](https://www.theguardian.com/commentisfree/2026/dec/08/ai-cryptography-digital-security "AI’s cryptography breakthroughs present a danger – and an opportunity | Bruce Schneier | The Guardian")と同じ内容だそうだ。
暗号を巡る[先週の騒動]({{< relref "./ai-breaks-crypto.md" >}} "RSA が破られたとか誰が言い出したのやら")を受けてのものらしい。

一連の噂や報道は不安を煽るものだが「心配するな」と述べている。
AI 以前から暗号研究者は，計算機の性能が向上し，解読技術が進歩し，並外れて優秀な人々が人生の相当な時間を暗号の突破に費やすことを見越してアルゴリズムを設計している。
AI がそうした進歩を加速させることは寧ろ歓迎すべきことだと述べている。

{{< fig-quote type="markdown" title="AI's Cryptography Breakthroughs Present a Danger—and an Opportunity" link="https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html" lang="en" >}}
We welcome that, even from AI. Every improvement in cryptanalysis informs how we design the next generation of cryptographic systems. AI is increasing the pace. In response, we need to increase the pace with which we deploy these advances. We know what to do; actually doing it is what’s hard.
{{< /fig-quote >}}

暗号研究者が「暗号が破られた」と言うとき，それは私たち一般の人の想像するものとは異なる。

{{< fig-quote type="markdown" title="AI's Cryptography Breakthroughs Present a Danger—and an Opportunity" link="https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html" lang="en" >}}
It sounds bad, but to us, it’s not. When someone discovers an attack that, say, requires a computer that’s only the size of the planet and takes one-tenth the age of the universe, we consider that a significant cryptographic break. It’s not enabling anyone to read your emails, empty your bank account, or impersonate you on WhatsApp, but it means the mathematics have moved forward—and we use that knowledge to improve the next algorithms we design.
{{< /fig-quote >}}

まぁ，暗号オタクたちは大騒ぎするだろうけどね（笑）

実際に暗号アルゴリズムは「破られる」たびに変遷を繰り返してきた。

{{< fig-quote type="markdown" title="AI's Cryptography Breakthroughs Present a Danger—and an Opportunity" link="https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html" lang="en" >}}
The DES algorithm from the 1970s was replaced with algorithms such as Idea in the 1990s and then AES in the 2000s. We updated our hash functions over the decades, from MD4 to MD5 to SHA, SHA-1, and SHA-256. We increased the parameter sizes of our public-key algorithms such as RSA and Diffie-Hellman, and also elliptic-curve systems. We have post-quantum cryptography standards: algorithms we believe are secure against a quantum computer, something that only exists today as a toy prototype in a few research labs.
{{< /fig-quote >}}

つまり，私たちがやりたいことは「危機に対応する」のではなく「危機が訪れる前に備える」ことなのである。
かつて Microsoft はハッシュ関数を MD5 から SHA に切り替えるのに10年を要した。
「危機が訪れる前に備える」とは，そのくらいのタイムスケールで行われるものである。

さらに Bruce Schneier さんは某 AI 大企業の態度に対してもネガティブな反応を示す。

{{< fig-quote type="markdown" title="AI's Cryptography Breakthroughs Present a Danger—and an Opportunity" link="https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html" lang="en" >}}
[Pauses](https://cybernews.com/ai-news/openai-anthropic-encryption-research/) on cryptoanalytic research by the frontier AI companies are not a solution. Smaller, open-source models are just a few months behind the state of the art. A few days ago, MiniMax, an AI lab based in Shanghai that makes its models free for anyone to download and use, released a [report](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf) describing several new AI-discovered cryptanalytic attacks. If there is new math to be discovered by AI, it will be—and soon.
{{< /fig-quote >}}

ポイントは「どのアルゴリズムが安全か」ではなく，アルゴリズムを更新する必要が起きたときに迅速に切り替えられるか否かである。
これを "crypto agility" と呼ぶらしい。
これは暗号技術そのものの問題ではなくインフラの問題であると Bruce Schneier さんは述べる。

{{< fig-quote type="markdown" title="AI's Cryptography Breakthroughs Present a Danger—and an Opportunity" link="https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html" lang="en" >}}
If this is alarming, it’s in the same way that climate change is alarming. It’s very unlikely to kill us tomorrow, but waiting decades is nearly certain to be catastrophic.
{{< /fig-quote >}}

数年あるいは数十年というスケールで危機に備えるというのはなかなか大変なことである。
上の引用で地球温暖化への対応に喩えているが，それは政治的な問題でもあると思う。

リスク管理は政治と切り離せない。
昨今の各国政治家はこれに適応できるのかね。

## AI による "The Art of Computer Programming" のレビュー {#math}

お次は "[The Art of Computer Programming](https://www-cs-faculty.stanford.edu/~knuth/taocp.html "The Art of Computer Programming")" の著者である [Donald E. Knuth](https://en.wikipedia.org/wiki/Donald_Knuth "Donald Knuth - Wikipedia") 博士によるクリスマス講演について書かれた記事である。

- [Donald Knuth, Near The End — LessWrong](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end)

話の枕で笑ってしまった。

{{< fig-quote type="markdown" title="Donald Knuth, Near The End" link="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end" lang="en" >}}
I have the same hubris as almost everyone else who owns his books: I plan to read them, honestly I do, but after a few pages, my eyes grow heavy. I’ll do an exercise or two, and promise to pick it up again, when I have more time.
{{< /fig-quote >}}

私も身の程知らずなので，いつか読みたいと思いつつ，この歳になってしまった。
上の記事の著者は数ページずつでも読んでいるだけマシである（笑）

{{< ruby "それはさておき" >}}閑話休題{{< /ruby >}}

Knuth 博士はかの著書の誤りを報告した人に，報奨金を送っていたらしい。
それが2025年から急増し，報奨金制度を一時停止せざるを得なかったそうだ。

それだけでなく，著書で未解決のまま提示されていた研究課題にも回答が寄せられ始めた。

{{< fig-quote type="markdown" title="Donald Knuth, Near The End" link="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end" lang="en" >}}
Next to the growing tarfiles of errata on [his site](https://www-cs-faculty.stanford.edu/~knuth/news.html), Knuth added a “BREAKING NEWS” section, filled with new automated answers to the problems that he had only begun to ask. It felt like the directionality of the chiding had switched over. Now it was the descendants of Wolfram’s little helper reminding Knuth that, in turn, he might have better things to do. Perhaps there were [more organs for him to play on](https://www-cs-faculty.stanford.edu/~knuth/organ.html); artwork to admire?
{{< /fig-quote >}}

{{< fig-quote type="markdown" title="Donald Knuth, Near The End" link="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end" lang="en" >}}
I heard him say, I think, that an agent had found a new error, a more fundamental one, in one of his proofs. When he wrote to the handful of scholars who might understand the implications, one had written back with a fix that could (somewhat unaesthetically) save the argument. It had been suggested by his agent, he told Knuth. Don and his peers, acting as the corresponding secretaries for their bots.
{{< /fig-quote >}}

AI が提示した「回答」の連絡係として数学者たちが動くという本末転倒。

この記事の著者は YouTube で講演を聴いてたようだが，途中で寝落ちしてしまったらしい。
配信は今のところ非公開になってるそうだ。
いやそんなオチかよ（笑）

彼が寝落ちした後の話はコメントに寄せられている。
それによると Knuth 博士曰く:

{{< fig-quote type="markdown" title="Donald Knuth, Near The End" link="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end" lang="en" >}}
“Maybe intelligence is only a matter of knowing so many things . . . It is more a matter of scale than people like me thought it was.”
{{< /fig-quote >}}

質疑応答で「ご自身でAIを使ったことはあるか？」という問いに答えて曰く:

{{< fig-quote type="markdown" title="Donald Knuth, Near The End" link="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end" lang="en" >}}
“I haven't. I don't want my brain to rot. All my life I've done things the hard way. I feel very strongly, the best way I've ever understood something is to write a program for it.”
{{< /fig-quote >}}

これらの応答は私にも刺さるので，敢えて機械翻訳も上げておこう。

{{< div-ai type="markdown" >}}
「知性というのは，ただどれだけ多くのことを知っているか，というだけの問題なのかもしれない……。私のような人間が考えていた以上に，知性はむしろ規模に左右されるものなのだ。」
{{< /div-ai >}}

{{< div-ai type="markdown" >}}
「まだやっていません。頭がなまるのは嫌なので。昔からずっと，何をするにもあえて苦労する道を選んできました。何かを理解するのにいちばん役立つのは，そのためのプログラムを書くことだと強く思っています。」
{{< /div-ai >}}

あっ，ちょっと分かる。
仕事はともかく，余暇で書く趣味のコードは今も半分くらい自力で書いている。
手業が錆びるのは勿体ないという貧乏たらしい理由だが。
でも，これからの若い人には通用しない理由だろうなぁ，という自覚はある。

仮に今の AI バブルが弾けたとしても生成 AI 以前には戻れないだろう。
AI が当たり前の世界では「人類は万物の霊長」などと誇れなくなるだろうし，上の引用にもあるように，そもそも知能が規模の問題だとするなら，[シンギュラリティ]({{< ref "/remark/2017/09/the-myth-of-the-singularity.md" >}} "『シンギュラリティの神話』を読む")を待つまでもなく進化の階梯を機械に譲る準備を始めるべきではないのか，などと取り留めのないことを考えてしまう。
だって，今ですら人間の数学者が機械の連絡係をしてるんだよ。

来年はどういう年になるんだろうねぇ...

## ブックマーク

- [Ubuntu Certified Security Scanner Program，ポスト量子暗号（PQC）への移行，Ubuntu 27.04（tenacious）の開発：26.04 to 26.10のアップグレードの開始・ドキュメントの統合 | gihyo.jp](https://gihyo.jp/admin/clip/01/ubuntu-topics/202612/11)
