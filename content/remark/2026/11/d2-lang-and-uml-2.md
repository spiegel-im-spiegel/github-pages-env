+++
title = "D2 言語と UML (2)： 先に C4 モデルについて書いておくか"
date =  "2026-11-30T16:32:55+09:00"
description = "たぶん D2 って C4 モデルで管理しやすいように設計されているんじゃないかな"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "uml", "d2-lang", "engineering", "c4-model", "design" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

[前回]から続けて [D2] について調べているのだが，[PlantUML] と比較しても UML の各図で使う部品が足りない印象。
それだけじゃなく，フローチャートや ER 図のような基本的な図を書くのにも足りてないんじゃないかな。
[D2] より [PlantUML] のほうが表現力が高いのは年季の差だと思うので，むしろ納得するところではあるが，それにしても足りなさすぎじゃね？ と思うわけですよ。

「なんでかなぁ」と考えて，たぶん [D2] って [C4 モデル][C4 model]で管理しやすいように設計されているんじゃないかな，と思ったり。

というわけで今回は，先に [C4 モデル][C4 model] について覚え書きとして記しておくことにする。

## 目次

1. [d2 コマンドのインストール]
2. [先に C4 モデルについて書いておくか] ← イマココ
3. [書体とフォント]
4. [D2 機能を Go ツールに組み込む]（番外編）
5. [D2 コードを Go で組む]（番外編2）

[d2 コマンドのインストール]: {{< ref "/remark/2026/11/d2-lang-and-uml-1.md">}} "D2 言語と UML (1)： d2 コマンドのインストール"
[先に C4 モデルについて書いておくか]: {{< ref "/remark/2026/11/d2-lang-and-uml-2.md">}} "D2 言語と UML (2)： 先に C4 モデルについて書いておくか"
[書体とフォント]: {{< ref "/remark/2026/12/d2-lang-and-uml-3.md">}} "D2 言語と UML (3)： 書体とフォント"
[D2 機能を Go ツールに組み込む]: {{< ref "/golang/d2-lang-and-golang.md" >}} "D2 言語と UML 番外 (1)： D2 機能を Go ツールに組み込む"
[D2 コードを Go で組む]: {{< ref "/golang/d2-lang-and-golang-2.md" >}} "D2 言語と UML 番外 (2)： D2 コードを Go で組む"

## C4 モデルとは

[C4 モデル][C4 model]とは，ソフトウェアの構造を **外側から内側へ** 段階的に描くための，ダイアグラム（ソフトウェアアーキテクチャ図）の **考え方** である。
名前の "C4" は以下の 4 つの階層を表している。

{{< fig-quote type="markdown" title="ソフトウェアアーキテクチャのためのC4モデル" link="https://www.infoq.com/jp/articles/C4-architecture-model/" >}}
- **(System) Context** : 構築しようとしているソフトウェアシステムが、それを使用する人や関連する他システムとの相互作用の観点からどのような位置づけにあるのかを図示します
- **Containers** : ソフトウェアシステムを拡大したもので、それを構成するコンテナ（アプリケーション、データストア、マイクロサービスなど）を図示します。技術的な決定事項もこの図の重要な一部です
- **Components** : 個々のコンテナの内部コンポーネントにまで拡大したものです。これらのコンポーネントは、コードベースのなかの実際の抽象概念（たとえば、コードのグループ化など）にマップしなければいけません
- **Code** : もしあなたが望むのであれば、個別のコンポーネントを拡大してどのように実装されているかまで図示できます
{{< /fig-quote >}}

{{< fig-img-quote src="./c4-static.png" title="Static structure diagrams" link="https://c4model.com/diagrams" lang="en" width="1920" >}}

ポイントは各階層のダイアグラムを誰が描いて誰が読むのか，そして内容について範囲と粒度を定めて描くことにあるようだ。

ダイアグラムを（たとえば UML のルールに従って）厳密に描くのは大変である。
しかも，頑張って書いた図が現状のコードと整合してなかったり，挙げ句には誰も読んでくれずゴミと化してしまうことも，ままある話である。

{{< fig-quote type="markdown" title="ソフトウェアアーキテクチャのためのC4モデル" link="https://www.infoq.com/jp/articles/C4-architecture-model/" >}}
しかしながら、あなたがこれまでに見てきた大多数のソフトウェアアーキテクチャ図は箱と線が乱雑で大変困惑したことでしょう。[アジャイルソフトウェア開発宣言](http://agilemanifesto.org/)の不運で意図していない副作用は、多くのチームが（UMLの使用を含む）図解や文書化の取り組みをやめたり縮小してしまったことです。

今日ではこういったチームは、ホワイトボードに描いたアドホックな図や、Microsoft Visioのような汎用的なツールの併用に依存する傾向があります。これらの取り組みについて[Ionut Balosin](https://www.linkedin.com/in/ionutbalosin/)氏は昨年、"[The Art of Crafting Architectural Diagrams](https://www.infoq.com/articles/crafting-architectural-diagrams)"を投稿しています。このなかでは、不可解な表記法や不明瞭なセマンティクスに関連した、いくつもの一般的な問題が解説されています。

曖昧なソフトウェアアーキテクチャ図は誤った理解を招き、良いチームをも減速させます。我々の業界では、より良いソフトウェアアーキテクチャ図を作成しようと真摯に努めていくべきです。
{{< /fig-quote >}}

そこで [C4 モデル][C4 model]では，表記ルールをかっちり決めるのではなく，各要素に名前や説明を加えて，誰が見ても理解できるよう曖昧さを排除することに重点を置いている。
たとえば，上の図の "System Context" を抜き出してみると，こんな感じになっている。

{{< fig-img-quote src="./system-context-org.png" title="System context diagram" link="https://c4model.com/diagrams/system-context" lang="en" width="1710" >}}

これを [D2] で描いてみよう。
ついでに凡例（legend）も記述しておく。

まずは各要素のスタイルを `vars` 要素内に定義する。

```text
vars: {
  ...

  styles: {
    customer: {
      stroke: "#2B8700"
      font-color: "#2B8700"
      stroke-width: 3
    }
    internet_banking: {
      stroke: "#1670C5"
      font-color: "#1670C5"
      stroke-width: 3
    }
    email_service: {
      stroke: "#C8102E"
      font-color: "#C8102E"
      stroke-width: 3
    }
    core_banking: {
      stroke: "#F08000"
      font-color: "#F08000"
      stroke-width: 3
    }
    relationship: {
      stroke: "#444444"
      stroke-dash: 5
    }
  }

  ...
}
```

続けて `vars` 要素内に凡例を定義する。

```text
vars: {
  ...

  d2-legend: {
    customer: "Person, Customer" {
      shape: c4-person
      style: {
        ...${styles.customer}
      }
    }

    internet_banking: "Internet Banking System" {
      shape: rectangle
      style: {
        ...${styles.internet_banking}
      }
    }

    email_service: "Amazon Web Services Simple Email Service" {
      shape: rectangle
      style: {
        ...${styles.email_service}
      }
    }

    core_banking: "Core Banking System" {
      shape: rectangle
      style: {
        ...${styles.core_banking}
      }
    }

    relationship_from -> relationship_to: "Relationship" {
      style: {
        ...${styles.relationship}
      }
    }

    relationship_from.style.opacity: 0
    relationship_to.style.opacity: 0
  }

  ...
}
```

各要素に対して `style: { ...${styles.<スタイル名>} }` の形でスタイルを適用しているのがお分かりだろうか。

最後に本体の図を記述する。

```text
customer: |md
  ## Personal Banking Customer
  [Person]

  A customer of the bank with one<br/>
  or more personal bank accounts.
| {
  shape: c4-person
  style: {
    ...${styles.customer}
  }
}

internet_banking: |md
  ## Internet Banking System
  [Software System]

  Allows customers to view<br/> information about their bank<br/>
  accounts and make payments via<br/> the web.
| {
  shape: rectangle
  style: {
    ...${styles.internet_banking}
  }
}

ses: |md
  ## Amazon Web Services Simple Email Service
  [Software System]

  Cloud-based email service provider.
| {
  shape: rectangle
  style: {
    ...${styles.email_service}
  }
}

core_banking: |md
  ## Core Banking System
  [Software System]

  Handles core banking functions<br/> including customer information,<br/>
  bank account management,<br/> transactions, etc.
| {
  shape: rectangle
  style: {
    ...${styles.core_banking}
  }
}

customer -> internet_banking: "Views account balances and\nmakes payments using" {
  style: {
    ...${styles.relationship}
  }
}

ses -> customer: "Sends e-mails to" {
  style: {
    ...${styles.relationship}
  }
}

internet_banking -> ses: "Sends e-mails to customers\nusing" {
  style: {
    ...${styles.relationship}
  }
}

internet_banking -> core_banking: "Gets bank account\ninformation from and makes\npayments using" {
  style: {
    ...${styles.relationship}
  }
}
```

これでスタイルは流用しつつ，凡例やダイアグラムを記述できるだろう[^d1]。

[^d1]: ソースコードを複数に分割してコンパイル時にインポートする方法もあるが，ここでは割愛する。

完成形の [D2] ソースファイルを[ここ]({{< rlnk "/remark/2026/11/d2-lang-and-uml-2/system-context.d2" >}})に置いておく。
コンパイル結果は以下の通り。

{{< fig-img src="./system-context.png" title="System context diagram compiled by D2" link="./system-context.svg" lang="en" width="2692" >}}

各要素の配置は違うが要素間の関係はうまく再現できていると思う。

このように [D2] では各要素内に，平文テキストだけでなく，Markdown やプログラムコード，さらには数式（！）も簡単に埋め込むことができる。
[D2] のコードは基本テキストなので[^d21]，バージョン管理も容易に行える。

[^d21]: [D2] では任意のフォントや画像データも埋め込める。

そうそう。
提唱者の Simon Brown さんによる著作 "[The C4 Model](https://www.oreilly.com/library/view/the-c4-model/9798341660113/ "The C4 Model")" の邦訳版が，近日中にオライリー・ジャパンから出版される。

{{< linkcard "cb140fd0939538ceb3e5872f091cb284ce66e8e1" >}} <!-- C4モデル - O'Reilly Japan -->

[C4 モデル][C4 model]については，これを買ってから本格的に勉強するかな。

## おまけで UML バージョン 2.5.1 について

ついでなので UML についても少し。

UML は2017年にリリースされたバージョン 2.5.1 が最新である。

- [About the Unified Modeling Language Specification Version 2.5.1](https://www.omg.org/spec/UML/2.5.1/About-UML)

このバージョンで規定されている UML 図は以下の14種類である。

| 分類 | 図の種類 | 主に表すこと |
|---|---|---|
| 構造図 | クラス図 | クラスや属性，操作，クラス間の関係 |
| 構造図 | オブジェクト図 | 特定時点におけるオブジェクトと関係 |
| 構造図 | パッケージ図 | モデルや要素のグループ分けと依存関係 |
| 構造図 | コンポーネント図 | ソフトウェア部品と提供・要求インターフェース |
| 構造図 | 複合構造図 | クラス内部の部品や接続 |
| 構造図 | 配置図 | ソフトウェア要素と実行環境・機器の配置 |
| 構造図 | プロファイル図 | ステレオタイプなどによるUMLの拡張 |
| 振る舞い図 | ユースケース図 | 利用者や外部システムと，システムが提供する機能 |
| 振る舞い図 | アクティビティ図 | 業務や処理の流れ |
| 振る舞い図 | ステートマシン図 | 状態と，イベントに応じた状態遷移 |
| 振る舞い図 | シーケンス図 | オブジェクト間のメッセージと時間順序 |
| 振る舞い図 | コミュニケーション図 | オブジェクト間の接続とメッセージ |
| 振る舞い図 | 相互作用概要図 | 複数の相互作用を含む全体の制御の流れ |
| 振る舞い図 | タイミング図 | 時間経過に伴う状態や値の変化 |

もちろんすべて書かなければいけないわけではなく，必要に応じて，作成していけばよい。
クラス図，ユースケース図，アクティビティ図，ステートマシン図，シーケンス図といったあたりはよく使われるだろう。
一方で 2.1.5 で追加されたプロファイル図は実際の業務で使うことはほとんどないと思われる[^u1]。

[^u1]: 開発用フレームワークの中には UML からコードを生成する機能を持つものもある。このため UML に基づく作図は正確性を求められることが多い。

UML も [C4 モデル][C4 model]もダイアグラムを表現するための手法であるが，考え方や用途が異なっている。
この辺を [Kagi Assistant] が上手くまとめてくれたので載せておこう。

{{< div-ai type="markdown" >}}
いちばん大きな違いは，**C4は「どの粒度でアーキテクチャを見るか」を整理する枠組みで，UMLは「さまざまな種類のモデルを記述するための標準化された図の言語」** だという点です。OMGはUMLを，ソフトウェアシステムの成果物を可視化，仕様化，構築，文書化するためのグラフィカルな言語と定義しています。

| 比較点 | C4 モデル | UML |
|---|---|---|
| **中心となる考え方** | システムを俯瞰図からコード側へ，段階的に拡大して説明します | 目的に応じた複数の図の種類を使ってモデルを記述します |
| **図の種類** | Context，Container，Component，Codeが基本です | クラス図，シーケンス図，状態機械図，配置図などがあります。 |
| **表記法** | 特定の図形や記法を必須にしていません。図だけで意味が伝わるように，役割や関係を明記することを重視します。 | 図の種類ごとに標準化された記法があります |
| **得意なこと** | システムの境界，構成，責務，連携を，異なる立場の人にも伝えることです | クラス構造，振る舞い，状態遷移など，より細かな設計を表現することです |
| **使い分け** | アーキテクチャの全体像や構成を段階的に共有したいときに向いています | 特定の振る舞いや詳細設計を厳密に表したいときに向いています |

なお，C4とUMLは二者択一ではありません。C4の図はUMLの記法で描くこともできますし，C4では表現しにくい状態遷移や詳細な振る舞いには，UMLの図を補助的に使えます。C4公式も，必要に応じてUMLの状態図などで補う方法を案内しています。
{{< /div-ai >}}

実際に [D2] で UML 図をどう表現するのかについては，次回以降ということで。

## ブックマーク

- [C4モデル入門 - Qiita](https://qiita.com/ishiganto/items/d84c647fba35bdd094f3)
- [C4モデル](https://zenn.dev/nac/articles/n33467_c4model)
- [UML図の種類一覧：全14種類の使い分けと工程別早見表・PlantUML例 - 株式会社RJC](https://www.r-jc.jp/news-blog/4766/uml図の種類一覧全14種類の使い分けと工程別早見表plantuml例/)
- {{< pdf-file title="UMLを使い始めてみよう" link="https://www.ogis-ri.co.jp/otc/hiroba/technical/IntroUML/introUML.pdf" >}}
- [UML超入門_第2章](https://objectclub.jp/technicaldoc/uml/umlintro2) : かなり古い

[前回]: {{< ref "/remark/2026/11/d2-lang-and-uml-1.md">}} "D2 言語と UML (1)： d2 コマンドのインストール"
[D2]: https://d2lang.com/ "D2: Declarative Diagramming -- A modern language that turns text to diagrams"
[PlantUML]: https://plantuml.com/ "Open-source tool that uses simple textual descriptions to draw beautiful UML diagrams."
[C4 model]: https://c4model.com/ "C4 model"
[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
