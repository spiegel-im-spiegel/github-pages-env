+++
title = "RSA が破られたとか誰が言い出したのやら"
date =  "2026-12-03T15:38:16+09:00"
description = "AI を使ったアルゴリズム解析は今後加速するかもしれんねぇ。"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "cryptography", "risk", "artificial-intelligence", "security", "management", "nist" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

詳しい経緯は piyolog さんの以下の記事をどうぞ。

- [RSA-2048がAIで破られたとする噂についてまとめてみた - piyolog](https://piyolog.hatenadiary.jp/entry/2026/12/01/141605)

ホンマ，誰が言い出したのやら。
噂，千里を走る。
掠るどころかニアピンすらしてねーぢゃん。
かつての RSA 解読チャレンジは[終了](https://www.scientificamerican.com/blog/observations/record-232-digit-number-from-cryptography-challenge-factored/ "Record 232-digit number from cryptography challenge factored | Scientific American")してしまったが，他にも[賞金付きのイベント](https://terraquantum.swiss/news/breaking-rsa-clock-tripwire/ "A Clock and a Tripwire: How the Breaking RSA Challenge Tracks Classical Progress and Watches for Quantum")はあるんだから，そっちで解いてみせろよって話である。

{{< ruby "それはさておき" >}}閑話休題{{< /ruby >}}

何故か今回の噂に絡む（AI 企業の株価操作か？ と陰謀論に走りたくなる）形で出てきた Anthropic の論文について，我らが Bruce Schneier 先生が言及されているので紹介してみる。

- [Will AI Break Cryptography This Week? - Schneier on Security](https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html)

今回話題になっている論文は耐量子計算機暗号（Post-Quantum Cryptography; PQC）として有力視されている格子暗号（lattice-based cryptography）の ML-KEM および ML-DSA の攻略に関するものらしい。
ちなみに ML-KEM と ML-DSA は2024年に米国 NIST の標準となっている。

- [FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard | CSRC](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 204, Module-Lattice-Based Digital Signature Standard | CSRC](https://csrc.nist.gov/pubs/fips/204/final)

まず大前提として，実用的な量子コンピュータはまだ登場していない。

{{< fig-quote type="markdown" title="Will AI Break Cryptography This Week?" link="https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html" lang="en" >}}
Also, that the attack requires a quantum computer. We don’t have one of those in anything but toy versions yet.
{{< /fig-quote >}}

なので，論文の内容に関わらず，今すぐどうこうという話ではない。
とはいえ，昨今の量子コンピュータの進歩は著しいので，今後の動向を注視していくべきだろう。

前述の RSA の噂とも絡むと思うが，そもそも公開鍵暗号は対称暗号に比べて弱いため，ターゲットになりやすい。

{{< fig-quote type="markdown" title="Will AI Break Cryptography This Week?" link="https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html" lang="en" >}}
Two, public-key algorithms are more vulnerable than symmetric algorithms: block and stream ciphers, hash functions. Former Bletchly Park cryptanalyst Ian Cassells once said that “cryptography is a mixture of mathematics and muddle, and without the muddle the mathematics can be used against you.” Public-key cryptography has a much higher math-to-muddle ratio—making those algorithms easier targets for superhuman mathematical research techniques.
{{< /fig-quote >}}

「暗号とは数学と混沌が入り混じったもの（cryptography is a mixture of mathematics and muddle）」という喩えは分かりやすいな。
この喩えで言うなら，公開鍵暗号は数学に対する混沌の比率が低いため攻略対象になりやすい，ということのようだ。

さらに言うと格子暗号のアルゴリズムは（RSA や Diffie‑Hellman のような1970年代から存在するアルゴリズムより）若いという問題がある。
格子暗号の安全性についての研究は比較的新しく，それだけに攻略のターゲットになりやすいそうだ。

{{< fig-quote type="markdown" title="Will AI Break Cryptography This Week?" link="https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html" lang="en" >}}
Three: Of those, the new post-quantum lattice-based algorithms are easier targets than algorithms that have been around since the 1970s like RSA and Diffie-Hellman. The security of lattice systems is still a relatively new field of study, unlike factoring and the discrete log problem. Elliptic curve systems are somewhere in the middle.
{{< /fig-quote >}}

故に Bruce Schneier さんは，この Anthropic 社の論文をポジティブに評価されている。

{{< fig-quote type="markdown" title="Will AI Break Cryptography This Week?" link="https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html" lang="en" >}}
More evidence—if you can even call it that—that this is related to lattice-based cryptosystems, perhaps even the ones that are current NIST standards. This is a good thing; we need a lot more cryptanalysis of those systems.
{{< /fig-quote >}}

AI を使ったアルゴリズム解析は今後加速するかもしれんねぇ。

ところで，日本の状況を調べてて知ったのだが，耐量子計算機暗号を含めた「CRYPTREC暗号リスト」改定のパブリックコメントを募集してたみたい。

- [「電子政府における調達のために参照すべき暗号のリスト（CRYPTREC暗号リスト）」の改定（PQC対応）に対する意見募集｜e-Govパブリック・コメント](https://public-comment.e-gov.go.jp/pcm/detail?CLASSNAME=PCMMSTDETAIL&id=145210792&Mode=0) : 2026-11-11 で〆切

CRYPTREC は毎年「[CRYPTREC Report](https://www.cryptrec.go.jp/eval_cmte.html "CRYPTREC | 暗号技術評価委員会")」を公開してるけど，AI を使った解析が一般的になるなら年1回では追いつかなくなるかもしれない。

毎度のことではあるが，道具はどんどん便利になっていくけど，人間というリソースが追いついてない感じがするよ。
足りないリソースをさらに機械で補おうとして，滅茶苦茶になっていく。

## ブックマーク

- [FIPS 205, Stateless Hash-Based Digital Signature Standard | CSRC](https://csrc.nist.gov/pubs/fips/205/final)
- [SP 800-230, Additional SLH-DSA Parameter Sets for Limited Signature Use Cases | CSRC](https://csrc.nist.gov/pubs/sp/800/230/ipd) (Draft)
- [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems > National Security Agency/Central Security Service > Press Release View](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
  - [NSAが安全性の高い新しい暗号方式「耐量子暗号」への即時移行を呼びかけ](https://gigazine.net/news/20261203-post-quantum-cryptography/)
- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities | CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

## 参考図書

{{% review-paapi "4314009071" %}} <!-- 暗号化 プライバシーを救った反乱者たち -->
{{% review-paapi "B015643CPE" %}} <!-- 暗号技術入門 第3版 -->
