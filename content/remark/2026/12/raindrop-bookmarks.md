+++
title = "ブックマークサービス Raindrop.io について"
date =  "2026-12-27T16:18:23+09:00"
description = "広告なし。データ転売なし。基本機能は無料で無制限に使える。ブックマーク管理は有料版が便利。"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "tools", "web", "bookmark", "privacy" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

[Kagi 検索][Kagi Search]や[アシスタント][Kagi Assistant]の Android アプリの認証がおかしくなってしばらく使えなかったのだが，ようやく元に戻ったみたいなので，試しに「稼働しているソーシャルブックマークのサービスってある？」と訊いてみたのだが，そこではてブと Pinterest と [Raindrop.io] を挙げてきた。

[Raindrop.io] のサイトをちょっと見てみたが，はてブのようなコミュニティ志向のサービスではなく，黙々とブックマークを集めて管理するのに向いているように見える。
ということで [Kagi Assistant] にもう少し詳しく調べてもらった。
今回は AI の回答が多めなのであしからず。

Pinterest はカテゴリがちょっと違うので今回は除外して，まずははてブとの比較をしてもらった。

{{< div-ai type="markdown" >}}
| 比較項目 | はてなブックマーク | Raindrop.io |
|:---|---|---|
| **主な用途** | 記事を保存しつつ，ほかの人が注目している記事や反応も見るサービスです。 | 自分のリンクを集めて整理し，あとから見つけやすくするブックマーク管理ツールです。 |
| **ほかの人の記事を探す** | 人気記事や新着記事を見られます。話題の記事を見つける用途に向いています。 | はてなのような人気・新着記事フィードが中心ではありません。自分で保存したものを管理する使い方が中心です。 |
| **コメントや交流** | 保存時にコメントを書けて，ほかの利用者も読めます。タグも共有され，記事についての反応を見たり発信したりできます。 | 保存したリンクへの個人メモや整理が中心です。コレクションを人に見せたり，共有相手を招待したりできますが，記事ごとの反応を集めるソーシャルサービスとは性格が異なります。 |
| **整理方法** | 主にタグで分類します。タグを自分の整理に使えるほか，他の人が記事を探す手掛かりにもなります。 | フォルダーのような「コレクション」とタグを組み合わせて整理します。コレクションは階層化できます。 |
| **検索** | 保存したブックマークを探せます。 | タイトル，説明，URL，タグ，メモなどを検索できます。保存したページ本文や PDF などの全文検索は Pro 向けです。 |
| **ページの保存コピー** | どちらかというと，ページへのリンクとコメント・タグを記録する使い方です。 | Pro では Web ページの保存コピーを作成でき，元ページが消えた場合などに保存時点の内容を見返せます。 |
| **公開・共有** | 公開して共有する使い方が基本ですが，ブックマーク単位で非公開にもできます。 | 保存内容は自分用に管理し，必要なコレクションだけ共有できます。公開ページは閲覧専用で，リンクを知る人が見られます。 |
| **料金の目安** | 無料で利用できます。 | 無料でもブックマーク，コレクション，タグ，端末の数は無制限です。全文検索やWebページの保存コピーなどはPro機能です。 |
| **日本語** | 日本語のサービスです。 | 日本語の Web サイトがあり，アプリの表示言語も変更できます。 |

- **気になる記事を保存しながら，日本語圏の話題やコメントも見たい**なら，はてなブックマークです。
- **自分だけの資料棚を作って，カテゴリ分けや検索をしっかり使いたい**なら，Raindrop.io です。
- **両方を使い分ける**のもよい方法です。はてなブックマークで記事を発見し，長く保存したいリンクや自分の資料は Raindrop.io に整理する，という使い方ができます。
{{< /div-ai >}}

データはドイツの AWS の DC にあるらしい。

{{< fig-quote type="markdown" title="Security & privacy - Raindrop.io Help" link="https://help.raindrop.io/security" lang="en" >}}
All data is stored in the cloud on **Amazon Web Services (AWS)** servers in **Frankfurt, Germany**. Three copies of your data are kept across distributed data centers in Germany at all times.
{{< /fig-quote >}}

[Raindrop.io] 自体は独立した自己資金調達型の製品で，投資家も親会社もないそうな。
またすべてのアプリはオープンソースで公開され，ブラックボックスはないとも言っている。

{{< fig-quote type="markdown" title="Security & privacy - Raindrop.io Help" link="https://help.raindrop.io/security" lang="en" >}}
Revenue comes entirely from [Pro subscriptions](https://help.raindrop.io/premium-features). There is no advertising, no data mining, and no selling of user data — your information is used only to run the service.

Every app — web, desktop, mobile, browser extension — is [open source on GitHub](https://github.com/raindropio). You can inspect exactly what data each app collects and where it goes. No black boxes.
{{< /fig-quote >}}

まぁ，きょうび大事なことだからね。

ちなみに Pro 機能はどんなことができるのかもまとめてもらった。
まずは AI 機能（[Stella AI](https://help.raindrop.io/stella "Stella AI - Raindrop.io Help")）から。

{{< div-ai type="markdown" >}}
| 使い方 | できること |
|:---|---|
| **自然な言葉で探す** | タイトルや正確なキーワードを思い出せなくても，「春ごろ保存した朝の習慣の記事」のように説明して探せます。見つけたブックマークへのリンクも回答に付くと案内されています。 |
| **要約・質問・比較** | 記事の要約，重要点の抽出，記事への質問，複数記事の比較，「読む価値があるか」の確認などができます。 |
| **YouTube の内容を把握** | 保存した動画の文字起こしをもとに，要約や要点の確認ができます。動画を最初から見ずに概要をつかむ用途に向いています。 |
| **記事を翻訳** | 保存した記事について，別の言語への翻訳を頼めます。 |
| **ライブラリを整理** | ブックマークをコレクションに振り分けたり，タグを付け直したり，重複を見つけたりできます。大きな変更は提案後に確認してから適用する設計です。 |
| **保存したものを再発見** | よく保存している話題や最近の保存傾向を尋ねたり，既存の保存物から読書リストを作ったりできます。 |

Stella のメッセージ数は Pro で無制限とされていますが，公平利用の条件があり，高負荷時には一時的な待ち時間が入る場合があります。会話は自動保存されますが，画面に表示されるのは直近100件までです。回答は正しいとは限らないため，大事な判断では元の記事を確かめてください。

プライバシーについて Raindrop.io は，Stella に使うオープンソースのLLMを自社インフラで運用し，データを第三者に渡さず，学習にも使わないと説明しています。Stella はチャットを開いて質問したときだけ動作するとのことです。
{{< /div-ai >}}

最後のプライバシーが云々ってのはこのことかな。

{{< fig-quote type="markdown" title="Is my data private? - Stella AI - Raindrop.io Help" link="https://help.raindrop.io/stella#is-my-data-private" lang="en" >}}
Raindrop.io uses an open-source LLM hosted on its own infrastructure — your data never leaves the servers and is never used for training. All communication is encrypted with TLS 1.2+.
{{< /fig-quote >}}

AI 機能以外ではこんな感じ。

{{< div-ai type="markdown" >}}
| 機能 | 内容 |
|:---|---|
| **本文検索・意味検索** | 保存ページの本文，PDF，EPUB，YouTube の文字起こしまで検索対象になります。意味検索では，完全一致の語句がなくても意味の近い保存物を見つけやすくなります。本文検索には保存コピーが必要な場合があります。 |
| **Web ページの保存コピー** | 保存時点のページを自動保存します。元ページが変更・削除されても見返せます。保存容量は無制限ですが，ログインが必要なページなど，保存できないサイトもあります。 |
| **リマインダー** | 後で見返したいブックマークに通知を設定できます。 |
| **重複・リンク切れの確認** | 重複ブックマークの検出や，リンク切れのチェックができます。 |
| **ハイライトへの注釈** | 保存したハイライトにメモを加えられます。 |
| **ファイル保存容量** | 手動アップロードは月 100 MB から月 10 GB へ増え，1ファイルの上限は 100 MB から 300 MB になります。 |
| **自動バックアップ** | 変更があった日にバックアップし，直近30件を保持します。Dropbox，Google Drive，OneDrive への保存にも対応しています。 |
{{< /div-ai >}}

全文検索機能が強力すぎるな。
主要クラウドストレージへの自動バックアップもよさそうである。
やっぱこれって片っ端からブックマーク（およびアップロード）して，後で検索や整理するような使い方なんだな。

試しに無料アカウントを作って少しだけ触ってみた。

YouTube のお気に入りと連携できると書いてあったので試してみようとしたのだが [IFTTT] 経由かぁ。
他のサービス連携も大体 [IFTTT] 経由のようだ。
一応 [IFTTT] はアカウントだけ残ってるんだけど（無料ユーザ），連携するかどうかはちょっと考えるか。

[Android アプリ](https://play.google.com/store/apps/details?id=io.raindrop.raindropio "Raindrop.io - Apps on Google Play")からも共有機能で問題なくブックマークできた。

無料版でしばらく使ってみて，よさそうなら Pro に切り替えてみようか。

[Kagi Search]: https://kagi.com/ "Kagi Search - A Premium Search Engine"
[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
[Raindrop.io]: https://raindrop.io "Raindrop.io — All-in-one bookmark manager"
[IFTTT]: https://ifttt.ai/explore "Explore Integrations - IFTTT"
