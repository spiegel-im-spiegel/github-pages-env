+++
title = "RSA が破られたとか誰が言い出したのやら【追記あり】"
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

RSA の噂に関する詳しい経緯は piyolog さんの以下の記事をどうぞ。

- [RSA-2048がAIで破られたとする噂についてまとめてみた - piyolog](https://piyolog.hatenadiary.jp/entry/2026/12/01/141605)

ホンマ，誰が言い出したのやら。
噂，千里を走る。
掠るどころかニアミスすらしてねーぢゃん。
かつての RSA 解読チャレンジは[終了](https://www.scientificamerican.com/blog/observations/record-232-digit-number-from-cryptography-challenge-factored/ "Record 232-digit number from cryptography challenge factored | Scientific American")してしまったが，他にも[賞金付きのイベント](https://terraquantum.swiss/news/breaking-rsa-clock-tripwire/ "A Clock and a Tripwire: How the Breaking RSA Challenge Tracks Classical Progress and Watches for Quantum")はあるんだから，そっちで解いてみせろよって話である。

## AI による格子暗号の攻略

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

前述の RSA の噂とも絡むと思うが，格子暗号を含め，そもそも公開鍵暗号は対称暗号に比べて弱いため，ターゲットになりやすい。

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

## CRYPTREC による評価レポート

ところで，日本の状況を調べてて知ったのだが，耐量子計算機暗号を含めた「CRYPTREC暗号リスト」改定のパブリックコメントを募集してたみたい。

- [「電子政府における調達のために参照すべき暗号のリスト（CRYPTREC暗号リスト）」の改定（PQC対応）に対する意見募集｜e-Govパブリック・コメント](https://public-comment.e-gov.go.jp/pcm/detail?CLASSNAME=PCMMSTDETAIL&id=145210792&Mode=0) : 2026-11-11 で〆切

CRYPTREC は毎年「[CRYPTREC Report](https://www.cryptrec.go.jp/eval_cmte.html "CRYPTREC | 暗号技術評価委員会")」を公開してるけど，AI を使った解析が一般的になるなら年1回では追いつかなくなるかもしれない。

毎度のことではあるが，道具はどんどん便利になっていくけど，人間というリソースが追いついてない感じがするよ。
足りないリソースをさらに機械で補おうとして，滅茶苦茶になっていく。

## 【追記1】 米国政府の動向

国家サイバー長官室（Office of the National Cyber Director），NSA（National Security Agency），CISA（Cybersecurity and Infrastructure Security Agency）による共同声明が出ている。

- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities | CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

（某おじいちゃん大統領のせいで "Super Intelligence" とか書かされてて草）

内容としては前節までの状況が直ちに影響を及ぼすものではないというもの。

{{< fig-quote type="markdown" title="Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities" link="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities" lang="en" >}}
Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography. However, with the rapid evolution of SI and the tremendous capabilities being developed, it is incumbent upon industry and the government to work together to expeditiously upgrade our digital infrastructure and cybersecurity capabilities, with the interests of the American people front of mind.
{{< /fig-quote >}}

さらに6月に耐量子計算機暗号（PQC）への移行準備を加速させる大統領令が発令されていることも併せて述べている。

{{< fig-quote type="markdown" title="Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities" link="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities" lang="en" >}}
In June, President Trump signed Executive Order 14412 (“Securing the Nation Against Advanced Cryptographic Attacks”) to accelerate the nation’s transition to a post-quantum cryptography readiness posture. As SI capabilities have advanced, the Administration has further accelerated this effort to strengthen cryptographic protections through a coordinated, whole-of-government and whole-of-industry approach.
{{< /fig-quote >}}

一方 NSA は単独で勧告を発令し，国家安全保障システム（National Security Systems; NSS）の所有者，運用者，ベンダーに対して PQC への移行を直ちに進めるよう促している。

- [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems > National Security Agency/Central Security Service > Press Release View](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

NSA は，CNSA (Commercial National Security Algorithm Suite) 2.0 の導入を優先し，暗号への依存関係を洗い出してリスクを評価し，移行計画を立てるよう勧告している。

ちょっと長いけど，そのまま引用する。

{{< fig-quote type="markdown" title="NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems" link="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" lang="en" >}}

**What should organizations do now?**

NSS owners and operators must prioritize implementation of Commercial National Security Algorithm Suite 2.0 (CNSA 2.0), identify quantum-vulnerable cryptographic dependencies and establish modernization plans.

[NSA just released an advisory, “Immediate Actions to Push Toward Post-Quantum,”](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) that outlines necessary steps that organizations can implement immediately.

Additionally, organizations should continue modernization and prioritize the following actions:

- Inventory cryptographic dependencies, including public-key algorithms, digital signatures, and firmware validation mechanisms.
- Prioritize quantum-resistant firmware signatures and hardware roots of trust, which may be difficult or impossible to update after acquisition.
- Specify CNSA 2.0 requirements in acquisitions and prioritize appropriately validated products.
- Develop transition plans for fielded equipment, including hardware replacement when necessary.
- Ensure systems support cryptographic agility, including sufficient processing power, memory, and capacity for future algorithm updates.
- Track and report quantum-vulnerable systems in accordance with applicable requirements.

**Next Steps**

Verify vendor PQC readiness and implement mitigations now.

Step 1: Inventory your cryptographic dependencies.<br>
Step 2: Assess risk.<br>
Step 3: Triage and implement.<br>
{{< /fig-quote >}}

CNSA 2.0 の暗号スイートについては [Kagi Assistant] に調べてもらったのだが以下のような感じらしい。

{{< div-ai type="markdown" >}}
主なアルゴリズムと役割は，次のとおりです。

| 用途 | アルゴリズム | 何をするものか |
|---|---|---|
| データの暗号化 | AES-256 | データ本体を暗号化します |
| 鍵の確立 | ML-KEM-1024 | 通信などで共有する鍵を安全に確立します |
| デジタル署名 | ML-DSA-87 | ソフトウェアなどの作成者や改変の有無を確認します |
| ハッシュ | SHA-384またはSHA-512 | データの要約値を作り，完全性確認などに使います |
| ファームウェア・ソフトウェアの署名 | LMSまたはXMSS | 機器のファームウェアやソフトウェアの署名に使います |

NSAのFAQでは，ML-KEM-1024とML-DSA-87は全ての機密区分向けとして示され，ファームウェア・ソフトウェア署名にはLMSやXMSSも認められています。一方，**SLH-DSAはCNSA 2.0には含まれず，NSSでの使用も承認されていない**とされています。[^3]

なお，ML-KEMはデータを直接暗号化する方式ではなく，暗号化に使う鍵を確立するための方式です。実際のデータ暗号化にはAES-256が使われます。[^3]

[^3]: {{< pdf-file link="https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF" title="Commercial National Security Algorithm Suite 2.0 and Quantum Computing Frequently Asked Questions" >}}
{{< /div-ai >}}

{{< pdf-file title="M-26-15" link="https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf" >}} によれば重要システムについては2030年までに PQC へ移行するスケジュールだったようだが NSA の勧告でさらに前倒しになるという感じだろうか。
この辺は今後の情報に注意する必要がありそうだ。

### 一方，日本政府は...

それに対して日本政府の動きはのんびりしたもののようだ。

- [RSA暗号解読のうわさ、平元デジタル相が政府に備えを要請](https://japan.cnet.com/article/35255575/)

{{< fig-quote type="markdown" title="RSA暗号解読のうわさ、平元デジタル相が政府に備えを要請 - CNET Japan" link="https://japan.cnet.com/article/35255575/" >}}
自民党の国家サイバーセキュリティ戦略本部長を務める平氏は、科学誌Natureが記事を紹介したXの投稿を引用した。平氏は自身の[投稿](https://x.com/TAIRAMASAAKI/status/2126843860227858717)で、米国などの同盟国・同志国や、最先端のAIを開発する企業、国際社会と危機感を共有し、連携を強めるよう政府に求めた。

内閣官房の国家サイバー統括室が2025年11月に公表した[中間とりまとめ](https://www.cas.go.jp/jp/seisaku/pqc/pdf/report_202511.pdf)では、政府機関などの情報システムを原則として2035年までに耐量子計算機暗号（PQC）へ移行することを目指す。
{{< /fig-quote >}}

軽くググってみたが，これよりも新しい情報は見当たらなかった。
2035年じゃ遅いかもしれんよ。

### 楕円曲線暗号は破られたか

Bruce Schneier さんが上述の NSA 勧告について言及されている。

- [NSA Urging Rapid Transition to Post-Quantum Cryptography - Schneier on Security](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)

もともと CNSA は P-384 や P-521 以外の ECDH/ECDSA パラメータを推奨してないそうで（EdDSA も同様），Bruce Schneier さんはこれを「楕円曲線システムへの破壊」と見なしているようだ。

{{< fig-quote type="markdown" title="NSA Urging Rapid Transition to Post-Quantum Cryptography" link="https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html" lang="en" >}}
This implies a break to elliptic curve systems. Almost certainly not a break that exposes operational systems, but one that significantly weakens the current parameters. (Remember that cryptographers have very different definitions of “broken” than regular people do. We think an algorithm is broken is if it weaker than expected, not if it can expose operational systems.)
{{< /fig-quote >}}

（最後の括弧書きの部分に注意。暗号学者は，アルゴリズムが期待よりも弱ければ「破られた」と表現するが，これは実際に運用されているシステムが直ちに危殆化したことを指すものではない[^c1]）

[^c1]: CRYPTREC の報告書などを見ても，既存アルゴリズムへの攻略論文は毎年のように出されているが，現行システムにダメージを与えるほどの危殆化はほとんどない。

NSA が CNSA 2.0 への移行を急かす理由は，おそらくこれだろう[^c2]。

[^c2]: Bruce Schneier さんは "The NSA does not make these sorts of statements lightly" と書かれているが，かつての NSA の所業を考えるとどうしても疑ってしまうんだよなぁ。だって NSA だよ。

暗号アルゴリズムの攻略に関しては AI 絡みで様々な噂が飛び交っているようだが，安易に乗っかるのは考えものである。
それでも（NSA ほど性急ではないにせよ）今後暗号スイートの標準が変わること（パラメータ強度の引き上げや（DSA のように）標準からの削除など）は予想できる。
焦らず状況を注視していくのが賢明だろう。
暗号オタクたちは今ごろ大騒ぎしてるだろうが（笑）

Bruce Schneier さんも

{{< fig-quote type="markdown" title="NSA Urging Rapid Transition to Post-Quantum Cryptography" link="https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html" lang="en" >}}
The post-quantum algorithms we have are all relatively new, and therefore far less cryptographically studied. That implies that they are more vulnerable to AI cryptanalysis, and not safer alternatives.
{{< /fig-quote >}}

と書かれているが，ここは激しく同意で，いま慌てて格子暗号に移行する理由はないと思っている。
まぁ，でも，備えだけはしておかないとね。

## 【追記2】 EFF の見解

[p2ptk.org](https://p2ptk.org/) さんから EFF 記事の翻訳が出ていた。
いつもながら有難いことです {{% emoji "ペコン" %}}

- [What This Week's Cryptography News Means for You](https://www.eff.org/deeplinks/2026/12/what-weeks-cryptography-news-means-you) (原文)
- [今週の暗号騒動は、あなたにとって何を意味するのか – p2ptk[.]org](https://p2ptk.org/security/5726)

EFF は今回の騒動（news）をふたつに分けて論じている。
ひとつは大量計算機暗号の攻略論文について，もうひとつは NSA の勧告についてである。
いずれもこの記事の関心領域と重なるので，この節で紹介しておく。

まず，最初の耐量子計算機暗号（PQC）の攻略論文については「暗号学者にとっては研究の有益な方向性を示すものだが、一般の人々にとっては「取るに足らない話」」と断じているのでスルーでいいだろう（笑）

もうひとつについては「詳細が公開されていないため、明確に語るのが難しい」としながらも以下のように述べている。

{{< fig-quote type="markdown" title="今週の暗号騒動は、あなたにとって何を意味するのか" link="https://p2ptk.org/security/5726" >}}
各国の国家安全保障機関は、量子コンピュータが実用化された暁に解読することを見越して、インターネット上のデータを大量に収集でき、実際にそうしている。これは「今すぐ収集、後で復号（harvest now, decrypt later）」と呼ばれる手法だ。今週明らかになった脆弱性によって変わりそうなのは、そうして収集されたデータの一部が、十分に大規模な量子コンピュータの登場を待たずして、近いうちに解読可能になりそうだという点である。
{{< /fig-quote >}}

Signal や iMessage は既に PQC に対応しているらしい。
OpenSSH も2025年のバージョン10から楕円曲線暗号（ECC）とのハイブリッド鍵（`mlkem768x25519-sha256`）が[鍵生成時のデフォルト](https://www.openssh.org/pq.html "OpenSSH: Post-Quantum Cryptography")になった。

Web ブラウザは少し複雑なようだ。

{{< fig-quote type="markdown" title="今週の暗号騒動は、あなたにとって何を意味するのか" link="https://p2ptk.org/security/5726" >}}
ハンドシェイク――ブラウザがウェブサーバとのセキュアな通信を確立する際の最初のステップ――は、多くのウェブサーバがすでに耐量子暗号に対応済みで、その恩恵を受けるには最新のブラウザさえあればよい。HTTPSのなかで最も優先的にアップグレードすべきなのはハンドシェイクなので、これは朗報だ。しかし、HTTPS向けの耐量子暗号の証明書はまだ広く普及しておらず、[開発が着々と進められている](https://blog.cloudflare.com/bootstrap-mtc)段階にとどまる。
{{< /fig-quote >}}

証明書に関しては，当面は鍵強度を上げることで対応することになるかもしれない。
たとえば，このブログサイトの証明書は Let's Encrypt から発行されているが RSA 2048 ビット鍵を使用しているようだ。
GitHub Pages による自動更新なので私が関与することではないが，ECC に不安があるというなら当面このままか（RSA にも不安があるなら）鍵強度を 3072～4096 ビット程度に上げるかもしれないねぇ。

{{< fig-quote type="markdown" title="今週の暗号騒動は、あなたにとって何を意味するのか" link="https://p2ptk.org/security/5726" >}}
業界には大規模かつ緊急の取り組みが求められるものの、ユーザへのメッセージはシンプルである――ソフトウェアを常に最新の状態に保ち、アップグレードされたアルゴリズムをいち早く受け取れるようにしておくこと。また、パスワードを使い回さず、二要素認証を導入するといった[デジタル衛生の基本](https://ssd.eff.org/playlist/want-security-starter-pack)も実践してほしい。そうしておけば、仮にどこかのウェブサイトやサービスのセキュリティが低下したとしても、ほかの場所では安全でいられる。
{{< /fig-quote >}}

そうか。
Web で PQC への移行が全面的に行われれば，古いブラウザや携帯端末では見れなくなるサイトが増えるのか。
ハッシュ関数の危殆化で MD5 → SHA-1 → SHA-2 と移行するたびに適応できないアプリやプラットフォームが取り残されてきたが，今後似たようなことが起きるかもしれない。

## 【2026-12-31 追記3】 NSA による追加の声明

- [USG Follow-Up Joint Statement on Post-Quantum Cryptography > National Security Agency/Central Security Service > Press Release View](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)

民間部門向けの追補的な声明。
以下の暗号方式について優先的に PQC へ移行するよう求めている。

{{< fig-quote type="markdown" title="USG Follow-Up Joint Statement on Post-Quantum Cryptography" link="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/" lang="en" >}}
- DSA (Digital Signature Algorithm)
- Deprecated Diffie-Hellman groups (such as IKE groups 22, 23 and 24)
- Elliptic Curve Pairing-based cryptography
- Cryptography based on Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)
{{< /fig-quote >}}

{{< fig-quote type="markdown" title="USG Follow-Up Joint Statement on Post-Quantum Cryptography" link="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/" lang="en" >}}
- Of the above, DSA, the deprecated Diffie-Hellman groups, and pairing-based cryptography are the most vulnerable and should be mitigated immediately by configuring or updating to approved cryptography, implementing other compensating controls which eliminate exposure to adversary attack, and/or adding layers of protection until full configuration or updates can be implemented.
- Elliptic curve cryptography should be quickly transitioned in accordance with NSA’s CSA and guidance from NIST and CISA.
- High-value assets and related systems should be prioritized over other assets, assuming algorithms and exposure are the same.
- Along with algorithm brittleness and system value, prioritization should account for confidentiality risks to long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to adversarial attack (e.g., internet-facing versus internal system), and time to transition.
{{< /fig-quote >}}

NSA が特に移行を急がせている最初の3つは当然として，問題は「P-384 または P-521 以外の素数体楕円曲線に基づく暗号」だよな。
うちも EdDSA（Ed25519）鍵はあちこちで使ってるので，来年の早いうちに移行を考えるか。

でもなぁ PQC は微妙なんだよなぁ。
特に OpenPGP あたり。

## ブックマーク

- [FIPS 205, Stateless Hash-Based Digital Signature Standard | CSRC](https://csrc.nist.gov/pubs/fips/205/final)
- [SP 800-230, Additional SLH-DSA Parameter Sets for Limited Signature Use Cases | CSRC](https://csrc.nist.gov/pubs/sp/800/230/ipd) (Draft)
- [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems > National Security Agency/Central Security Service > Press Release View](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
  - [NSAが安全性の高い新しい暗号方式「耐量子暗号」への即時移行を呼びかけ](https://gigazine.net/news/20261203-post-quantum-cryptography/)
- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities | CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- [NSAが安全性の高い新しい暗号方式「耐量子暗号」への即時移行を呼びかけ](https://gigazine.net/news/20261203-post-quantum-cryptography/)
- [「危機に対応する」のではなく「危機が訪れる前に備える」 -- AI に関する四方山話]({{< ref "/remark/2026/12/ai-musings.md#crypto" >}})

[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"

## 参考図書

{{% review-paapi "4314009071" %}} <!-- 暗号化 プライバシーを救った反乱者たち -->
{{% review-paapi "B015643CPE" %}} <!-- 暗号技術入門 第3版 -->
