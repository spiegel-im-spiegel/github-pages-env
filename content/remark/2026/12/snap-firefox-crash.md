+++
title = "Ubuntu 26.10 カーネル 7.3.0-23-generic で Snap 版 Firefox がクラッシュする"
date =  "2026-12-23T13:40:00+09:00"
description = "今回の教訓：動いてるカーネルバージョンは安易に削除しない"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "ubuntu", "linux", "firefox" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

{{< div-box type="markdown" >}}
## 【2026-12-31 追記】

この問題は，カーネル `7.3.0-23-generic` に更新することで解消した。
以下の Issue の末尾にも解消した旨のコメントがある。

- [Bug #2193725 “Kernel regression: Firefox Snap 162.0 crashes with...” : Bugs : linux package : Ubuntu](https://bugs.launchpad.net/bugs/2193725)

関係者のご尽力に感謝します。
{{< /div-box >}}

## Snap 版 Firefox がクラッシュする

いやぁ，久しぶりに来たねぇ。

朝 APT リポジトリを `update` したらカーネルのアップデートが来てたので更新したのだが，直後から Firefox が起動しなくなった。
厳密には起動直後にクラッシュしてしまう。
幸い [ungoogled-chromium] は問題なく動いてるので当面はこれで凌ぐとして，どうするか。

カーネルが悪いのか Firefox が悪いのか判断できなかったので，とりあえず逃避して [Zen] を入れようと思い立ったが，こちらは無言のまま起動する気配がない。

これはいよいよヤバそうだ。

その後 Firefox をインストールし直してみたり Flatpak 版を試してみたりしたが，状況は変わらず。
お手上げとばかりに，[Kagi Assistant] に Firefox の障害に関する最新情報を調べるよう依頼した。
すると，今回の件は既に Issue として上がっているらしい。

- [Bug #2193725 “Kernel regression: Firefox Snap 162.0 crashes with...” : Bugs : linux package : Ubuntu](https://bugs.launchpad.net/bugs/2193725)

簡単に言うと，更新したばかりのカーネル `7.3.0-23-generic` に問題があって Snap 版の Firefox がクラッシュしてしまう，ということらしい。
以下は [Kagi Assistant] による要約。

{{< div-ai type="markdown" >}}
**Ubuntuで報告されている障害**

UbuntuのLaunchpadでは，カーネル`7.3.0-23-generic`に更新した後，Firefox Snapが起動直後にクラッシュする問題が報告され，ステータスは「Confirmed」です。報告者は，ひとつ前の`7.3.0-15-generic`では同じFirefoxとプロファイルで正常に起動し，`7.3.0-23`に戻すと再発したとしています。

エラーはglibcの`getaddrinfo`に関するアサーション失敗です。カーネルのAppArmorによるネットワーク制限，Snapの隔離環境，glibcの名前解決処理の相互作用が疑われていますが，**根本原因はまだ確定していません**。
{{< /div-ai >}}

Snap 版の Chromium や Flatpak 版アプリでも似たような報告があるらしい。

カーネルをひとつ前の `7.3.0-15-generic` に戻せば正常に起動するらしいので，まずはこれを試してみる。
幸い `7.3.0-15-generic` は消さずに残ってたので，起動時の GRUB メニューの "Advanced options for Ubuntu" で起動カーネルを選択できるはずである。

{{< div-box type="markdown" >}}
もし，以前のカーネルバージョンがないのであれば，以下の手順でインストールできる。

```text
$ sudo apt update
$ apt-cache policy linux-image-7.3.0-15-generic
$ sudo apt install linux-image-7.3.0-15-generic
```

`policy` に候補バージョンが表示されていればインストール可能。
{{< /div-box >}}

GRUB メニューを出すにはパソコン起動時に {{% keytop %}}`ESC`{{% /keytop %}} キーを押す（UEFI 起動の場合）。
あまり激しく連打するとメニューをすっ飛ばして `grub>` プロンプトが表示されることがあるので注意。
`grub>` プロンプトが表示される場合は

```text
grub> insmod normal
grub> normal
```

と打てば通常の GRUB メニューに戻る。
私は連打しすぎたせいか，何回かメニュー起動に失敗してしまった。

起動時に常に GRUB メニューを表示させたいなら

```text
$ sudoedit /etc/default/grub
```

でエディタを起動し，以下の設定を書き加え保存する。

```text
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
```

この設定で起動時に GRUB メニューが常に表示されるようになる。
何も操作しなければ5秒後に既定のカーネルで起動する。
また，変更した設定を記憶してくれるので，一度変更すれば，次回以降は何もしなくてよい。

設定を有効にするために，以下のコマンドを実行すること。

```text
$ sudo update-grub
```

カーネル `7.3.0-15-generic` で起動した状態。

```text
$ uname -r
7.3.0-15-generic

$ snap list firefox
Name     Version    Rev   Tracking       Publisher  Notes
firefox  162.0.2-1  9387  latest/stable  mozilla✓   -
```

これで無事に Firefox が起動した。
ついでに入れた [Zen] も起動した[^z1]。

[^z1]: [Zen] を使ってみた感想は「[Zen ブラウザを導入してみた]({{< relref "./trying-zen-browser.md" >}})」を参考にどうぞ。

残る問題は Firefox 上で日本語変換（Fcitx5）が効かなくなったことか。
これは，下手にあちこち弄るより，まともなカーネルがリリースされるまで保留した方がよさそうだ。

今回は [Kagi Assistant] にめちゃめちゃ助けられた。
特にネット検索は，私より AI の方が断然上手いので，ちょっと調べて分からなかったら遠慮なく訊くようにしている。
自力じゃ該当 Issue を見つけられなかったよ，多分。

{{< div-gen class="center" type="markdown" >}}
今回の教訓<br>
**あってよかった，バックアップ**<br>
**動いてるカーネルバージョンは安易に削除しない！**
{{< /div-gen >}}

## ブックマーク

- [Simple configuration (GNU GRUB Manual 2.16)](https://www.gnu.org/software/grub/manual/grub/html_node/Simple-configuration.html)
- [【firefox】「Old Firefox Data」というフォルダが自動作成⇒設定がすべてリセットされてしまった時の対処、復旧方法 - usedoor](https://usedoor.jp/howto/web/browser/old-firefox-data-folder-sakusei-reset/)
- [gnome-core26: fcitx5-frontend-gtk3 is blocked by AppArmor on Ubuntu 24.04, breaking fcitx5 in Firefox 160 snap · Issue #390 · ubuntu/gnome-sdk](https://github.com/ubuntu/gnome-sdk/issues/390)

[Kagi Assistant]: https://assistant.kagi.com/ "Kagi Assistant"
[ungoogled-chromium]: https://github.com/ungoogled-software/ungoogled-chromium "ungoogled-software/ungoogled-chromium: Google Chromium, sans integration with Google"
[Zen]: https://zen-browser.app/ "Zen Browser"

## 参考

{{% review-paapi "4295013498" %}} <!-- Linuxシステムの仕組み -->
