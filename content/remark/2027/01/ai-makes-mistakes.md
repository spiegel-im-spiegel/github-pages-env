+++
title = "AI は間違える"
date =  "2027-01-02T12:15:56+09:00"
description = "2027年の書き初め"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "artificial-intelligence", "engineering", "math", "intellectual-property", "risk" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

皆様，新年明けましておめでとうございます。
関係者の方々におかれましては，本年もよろしくお願いいたします {{% emoji "ペコン" %}}

何やら [{{% emoji "X" %}} では「あけおめことよろ」はセンシティブワード](https://togetter.com/li/2792133 "【注意喚起】Xにて「あけおめことよろ」という言葉がセンシティブ判定される可能性…過去にはアカ凍結されたケースも「Xくん思春期すぎだろ」 - Togetter")らしいですが，うちでは問題ありませんのでお構いなく（笑）

## AI は新しいアイデアを生み出しているのか

今回は Bluesky の TL に流れてきた TechCrunch の記事を起点にしようか。

- [AI is coming up with math that even experts find strange | TechCrunch](https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/)

昨年秋に「AI がリーマン予想を解いた」と話題になったアレである。

{{< fig-quote type="markdown" title="AI is coming up with math that even experts find strange" link="https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/" lang="en" >}}
Using a blend of the two that’s now being called “tensor geometry,” they cracked the Riemann hypothesis, often described as the biggest unsolved problem in math. The method grew out of the AI’s work on a problem about the logic circuits inside computer chips. It then applied much the same technique to a major algebra problem and, finally, to the Riemann hypothesis.
{{< /fig-quote >}}

しかし，その証明の「解読」については難航（？）しているようで

{{< fig-quote type="markdown" title="AI is coming up with math that even experts find strange" link="https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/" lang="en" >}}
What the Times leans into is the fact that even top mathematicians say they [don’t yet fully understand the new approach](https://www.nytimes.com/2026/12/31/science/ai-new-ideas-revisited.html). James Maynard, an Oxford number theorist and former skeptic, says these systems are starting to build real theories and that the math looks totally strange to him.
{{< /fig-quote >}}

などと書かれている。

記事の後半では「AI が本当に新しいアイデアを生み出しているのか」と問いかけているが，末尾に

{{< fig-quote type="markdown" title="AI is coming up with math that even experts find strange" link="https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/" lang="en" >}}
His point is that even remixed ideas can be new, and that if that remix is useful, “then you have to see it as a new idea.”
{{< /fig-quote >}}

と書かれている通り，既存のアイデアの組み合わせであっても，有用な新しい発想なら新しいアイデアと見なせるという考え方には同感である。
そもそも，人間のアイデアだって，ゼロから生み出したアイデアなんてほとんどないだろう。
誰もが皆，[巨人の肩に乗る小人](https://ja.wikipedia.org/wiki/%E5%B7%A8%E4%BA%BA%E3%81%AE%E8%82%A9%E3%81%AE%E4%B8%8A "巨人の肩の上 - Wikipedia")である。

文章や映像などの「創作」でも同じことが言えるだろうが，機械が次々と新しいアイデアを生み出していくのなら，今までそれを行ってきた人に与えられた「知的財産権」という特権制度は何なんだろうね？ と思う。
そういう意味で「AI による創作」や「AI によるアイデア」というのは興味深い。
これぞ破壊的イノベーション？

ただ，数学命題の証明は他者による「検算」が必要で，それは人間の役目である。
人間に「解読」できない証明にどんな意味があるのか甚だ疑問である（証明を「解読」することが命題になっている）。
そもそも「AI で解いた」と主張する OpenAI や Anthropic は，その証明の中身を本当に理解してるのかね。
自分で理解できない論文は，小学生の読書感想文にも劣るよ（笑）

## AI は間違える

（これは Mastodon で書き殴った文章の再掲載です）

AI 出力が便利なのは間違いなくて，人間ならウンザリするような作業や，倫理的にストレスがかかるようなことですら黙々とやってくれるのはありがたい。
でも，結局「AI は間違える」という前提がある以上，そこに人間が関与しないわけにはいかないというのが最重要ポイントなんだよ。
そして，そこが AI 以前の「情報技術」とは決定的に違うところだ。

AI 以前なら機械による出力は決定論的で，機械による出力が間違っているなら，それは機械を使っている（あるいは作ってる）人間が間違っていると言えた。
そこで明確に責務分担できていたのである。

でも AI は確率・統計論的に動いていて，その挙動や出力は常に「間違える」可能性を含んでいる。
故に AI 出力を人間が何らかの形で評価しフィードバックする必要がある。
つまり「AI 以後」は機械との責務分担のポイントが変わったのだ。

これの最たるものが倫理的な挙動だ。
AI に倫理観はなく，ルールでコントロールせざるを得ない。
人間風に言うなら究極のサイコパスだ。
しかもルールはフィードバックで上書き可能である。
大事なことなので[何度でも繰り返す]({{< ref "/remark/2026/07/what-is-an-autonomous-ai-agent.md" >}} "自律的な AI エージェントとは")が AI は辞書的な意味で「自律的ではない」のだ[^r1]。

[^r1]: そもそも倫理観は人や社会との関わりのなかで動的に構築されるものだ。人の社会の外側にいる AI が倫理観を持たないのは，ある意味当然だろう。鉄腕アトムが生まれた直後から何かしらの倫理観を持ってるのは異世界転生ものと同程度のファンタジーだと思う。どこぞの偉い坊さんが[工学的な自律性]({{< ref "/remark/2026/07/what-is-an-autonomous-ai-agent.md" >}} "自律的な AI エージェントとは")を誤解して[的外れなことを言ってる](https://mainichi.jp/articles/20261224/k00/00m/040/045000c)みたいだが，こういう輩が現れるから「自律的な AI」とか「自律的なエージェント」みたいな物言いは，ホンマに止めて欲しい。

AI は暴走しない。単に自律的ではないというだけである。

AI を人の社会や人のシステムに紐付けておきたいなら，便利だからと AI に任せきりにしたり，最終的な判断と責任を AI に転嫁しないよう構成すべきだろう。
見かけの知識量なら，クラウドの膨大な情報を背景にした AI は既に人を凌駕してるだろうし，[知能・知性が知識の規模を指す]({{< ref "/remark/2026/12/ai-musings.md#math" >}} "AI による “The Art of Computer Programming” のレビュー -- AI に関する四方山話")というのなら既に{{% ruby "シンギュラリティ" %}}特異点{{% /ruby %}}を超えてるかもしれない。
それでも AI に全てを任せるのは，サルに核ミサイルの発射ボタンを持たせるようなものである。

まぁ，地球の持続可能性（SDGs）のために人や人の社会を否定するのなら，サルに発射ボタンを持たせるのも一興かもしれないが（笑）
