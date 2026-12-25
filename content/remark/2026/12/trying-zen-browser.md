+++
title = "Zen ブラウザを導入してみた"
date =  "2026-12-24T15:26:02+09:00"
description = "思ったより快適に使えている。このまま乗り換えるのもアリかも知れない。"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "tools", "install", "linux", "ubuntu", "web", "firefox" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

[前回]，勢いで [Zen] を導入してみたのだが，せっかくの機会なのでもう少し使ってみようと思う。

## Zen とは

[Zen] は Firefox をベースにしたブラウザで，プライバシー重視を謳い，テレメトリやクラッシュレポートといったユーザの利用状況の収集をしないと[言っている](https://zen-browser.app/privacy-policy/ "Privacy Policy - Zen")。
また [AI チャット機能も無効化](https://github.com/zen-browser/desktop/pull/6244 "Disable AI chat stuff by default by noaione · Pull Request #6244 · zen-browser/desktop")されている[^ai1]。

[^ai1]: [Zen] の AI 機能無効化には賛否あるようだ。なお AI チャット機能の削除はされていないようで `about:config` 画面で `browser.ml.chat.*` で項目を検索すると色々出てくる。有効化して使えるかどうかは試していない。

見た目と使い勝手で言えば，縦型のタブバーとタブ管理機能が特徴と言える。
どうもこのタブ管理機能は Arc ブラウザの影響を受けているらしい。
[Arc 自体は既に開発を終了して，本格的に AI ブラウザへシフトしている](https://zenn.dev/mar_kun/articles/arc-alternative-browsers "Arcが2026年12月22日に終了するので、代替ブラウザを本気で選んだ")そうで，これを嫌った元 Arc ユーザが Zen へ流れているっぽい。

縦型タブは Firefox でも設定可能だが，使い勝手が全然違うので Firefox に慣れてるユーザは戸惑うかもしれない。
というか，私はだいぶ戸惑った。

以下は [Kagi Assistant] によるまとめ。

{{< div-ai type="markdown" >}}
**他ブラウザーと比べた特徴**

| ブラウザー | エンジンなど | 主な特徴と比較 |
|:---|:---|:---|
| **Zen** | Firefox 系の Gecko | 縦型タブを中心に，ワークスペース，分割表示，コンパクト表示などを備えています。 |
| **Firefox** | Gecko | Zen の土台です。基本的なブラウザー機能や拡張機能との親和性は共通しますが，Zen はタブ整理や画面構成を独自に拡張しています。 |
| **Chrome** | Chromium 系の Blink | Chromium の広い採用を背景に，ウェブサイトやウェブアプリとの互換性を期待しやすい系統です。 |
| **Safari** | WebKit | Apple のブラウザーです。Zen とはエンジンが異なるため，表示や動作に差が出る場合があります。 |
{{< /div-ai >}}

## Zen のインストールと設定

[Zen] は Windows，macOS，Linux のマルチプラットフォームに対応している。
Ubuntu は [Flatpak で導入可能](https://flathub.org/en/apps/app.zen_browser.zen "Install Zen on Linux | Flathub")である。

```text
$ flatpak install flathub app.zen_browser.zen
```

インストールして気がついたが，拡張機能の [uBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/ "uBlock Origin – Get this Extension for 🦊 Firefox (en-US)") が最初から入っていた。

拡張機能は Firefox のものをそのままインストールできるが，実際に動くかどうかは確認したほうがいいだろう。
私はあまり拡張機能は使わないのでたくさんは試してないが，[Kagi Search](https://addons.mozilla.org/ja/firefox/addon/kagi-search-for-firefox/ "Kagi Search for Firefox – 🦊 Firefox (ja) 向け拡張機能を入手") と [Kagi Translate](https://addons.mozilla.org/ja/firefox/addon/kagi-translate/ "Kagi Translate – 🦊 Firefox (ja) 向け拡張機能を入手") は問題なく動作しているのに対して [Kagi Privacy Pass](https://addons.mozilla.org/ja/firefox/addon/kagi-privacy-pass/ "Kagi Privacy Pass – 🦊 Firefox (ja) 向け拡張機能を入手") はブラウザの挙動がおかしくなってしまい，アンインストールした。
自宅機だから，まぁいいか。

[Firefox のコンテナ機能](https://support.mozilla.org/ja/kb/how-use-firefox-containers "Firefox コンテナーの使い方 | Firefox ヘルプ")は [Zen] でも利用できる。
この機能はとても重宝しているので [Zen] で使えるのはありがたい。

{{< fig-quote type="markdown" title="Firefox コンテナーの使い方 | Firefox ヘルプ" link="https://support.mozilla.org/ja/kb/how-use-firefox-containers" >}}
ウェブサイトは、あなたの端末にデータを保存します。このデータは、あなたの設定や、ショッピングカート内の商品のような他の一時的な情報を保存するために使用されます。また、あなたを 識別 し、同じアカウントにサインインした状態を維持するためにも使用されます。それだけでなく、ウェブサイトを横断してあなたを 追跡 するためにも使用され得ます。通常、一部のサイトのデータしか削除できません。Firefox コンテナーは、あなたに完全なコントロールを与えます。

コンテナーは、ウェブサイトがアクセスできるデータを分離し、各コンテナーを隔離された環境に変えます。異なるコンテナーのウェブサイトは、互いに通信できません。
{{< /fig-quote >}}

しかも [Zen] ではワークスペースごとにプロファイルとしてコンテナを設定できるのが素晴らしい。

これも実際に動かしてみて気がついたのだが `localhost` にアクセスすると，以下のように開発者用のツールバーが表示される。

{{< fig-img src="./localhost-with-zen.png" link="./localhost-with-zen.png" width="946" >}}

一目でアクセス先の見分けもつくし，マジで助かる。

Firefox の日本語入力の問題が解決するまでの繋ぎと思っていたが，思ったより快適に使えている。
このまま乗り換えるのもアリかも知れない。

そうそう。
[Zen] と日本語変換（Fcitx5）との相性はとてもいいです。
これもポジティブ評価のひとつだ。

## 【2026-12-25 追記】 Zen を既定のブラウザにする

私の環境の Flatpak 版 [Zen] は GUI 操作で「既定のブラウザ」に設定できなかった。
この場合は，以下のコマンドで既定のブラウザに設定できる。

```text
$ xdg-settings set default-web-browser app.zen_browser.zen.desktop

$ xdg-mime default app.zen_browser.zen.desktop x-scheme-handler/http

$ xdg-mime default app.zen_browser.zen.desktop x-scheme-handler/https

$ xdg-settings get default-web-browser
app.zen_browser.zen.desktop

$ xdg-settings check default-web-browser app.zen_browser.zen.desktop
yes

$ xdg-mime query default x-scheme-handler/http
app.zen_browser.zen.desktop

$ xdg-mime query default x-scheme-handler/https
app.zen_browser.zen.desktop
```

起動確認してみよう。

```text
$ xdg-open https://example.com

[2] Sandbox: CanCreateUserNamespace() clone() failure: EPERM
```

起動はできたが，変なエラーが出るなぁ。
[Kagi Assistant] に訊いてみたところ

{{< div-ai type="markdown" >}}
Firefox 系ブラウザーは，プロセスをさらに隔離するためにユーザー名前空間の作成を試みます。Flatpak ではアプリ自体がすでにサンドボックス内で動くため，その追加の名前空間作成が拒否され，`EPERM` と表示されることがあります。Mozilla の Bugzilla でも，Flatpak 版 Firefox の起動時に同じメッセージが出るケースが扱われており，致命的なエラーではないと説明されています。[^1] Zen の Flatpak でも同じ警告が報告されています。[^2]

**通常，この警告を消すために設定を変える必要はありません。** ただし，追加の名前空間分離が使えない状態ではあります。Mozilla の開発者による説明では，失われるのは名前空間による隔離などで，Firefox のサンドボックス機能全体が無効になるわけではなく，システムコール制限などは別に働きます。また，名前空間分離は多層防御の一部という位置づけです。[^3] Flatpak 自体のサンドボックスも，ホスト環境へのアクセスを制限します。[^4]

[^1]: [1981001 - Flatpak Sandbox: CanCreateUserNamespace() clone() failure: EPERM](https://bugzilla.mozilla.org/show_bug.cgi?id=1981001)
[^2]: [Doesn't start on Fedora 44 · Issue #14198 · zen-browser/desktop](https://github.com/zen-browser/desktop/issues/14198)
[^3]: [1756236 - Figure out how to chroot/use namespace isolation in flatpak](https://bugzilla.mozilla.org/show_bug.cgi?id=1756236)
[^4]: [Sandbox Permissions - Flatpak documentation](https://docs.flatpak.org/en/latest/sandbox-permissions.html)
{{< /div-ai >}}

と返ってきた。
とりあえずスルーということでいいかな。
[ぞーぺん][ZonePane]など，他アプリのリンクからの起動も問題なくできた。

あと，起動した画面がこんな感じのシンプルな UI だった。

{{< fig-img src="./little-zen.png" title="Little Zen" link="./little-zen.png" width="891" >}}

Little Zen というらしい。
ワークスペースとコンテナを選択してメインのブラウザ画面で開き直すことができる。
これはちょっと面白いな。

なお Firefox や Chromium に既定を戻す場合は，それぞれの GUI 設定でできる。

## ブックマーク

- [【Windowsブラウザ】Zen Browserに乗り換える話｜AppGrove - アプリの並木](https://note.com/appgrove/n/na6022d9dddcb)
- [Firefox アカウントなしでブックマークを同期する | Thredot](https://thredot.org/threads/FRBCKRTKZJ86E974) : [Zen] でもできるらしい

[前回]: {{< relref "./snap-firefox-crash.md" >}} "Ubuntu 26.10 カーネル 7.3.0-23-generic で Snap 版 Firefox がクラッシュする"
[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
[Zen]: https://zen-browser.app/ "Zen Browser"
[ZonePane]: https://zonepane.com/ "ZonePane - マルチSNSクライアント"

## 参考

{{% review-paapi "4295013498" %}} <!-- Linuxシステムの仕組み -->
