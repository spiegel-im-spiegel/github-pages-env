+++
title = "日本語変換 Meltype を試す"
date =  "2026-12-02T10:39:24+09:00"
description = "ほとんどの場合で変換キーを押さずに文章を入力できるのは，かなり気持ちがいい。これ，慣れたら戻れなくなるんじゃないだろうか。"
isCJKLanguage = true
image = "/images/attention/kitten.jpg"
tags = [ "tools", "linux", "language", "japanese", "ubuntu" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
  jsx = false
+++

たまに[良記事を見かける GIGAZINE][記事] から。

[Meltype] という日本語変換エンジンがあるらしい。
入力内容から日本語部分と英語部分を判別して，日本語は日本語に変換，英単語は英単語のまま入力するそうだ。
この判別に内蔵の AI ([三輪敬太](https://huggingface.co/Miwa-Keita "Miwa-Keita (Miwa)")さんによるニューラルかな漢字変換エンジン Zenzai) を使っているそうで，クラウドとのやり取りはないため，入力内容が外部に漏れる心配はなさそうである（設定で llama-server の AI エンジンを利用可能。AI 変換そのものを無効化することもできる）。

何より Windows, macOS, Linux のマルチプラットフォーム対応なのがよい。
というわけで，まずは Linux 版を試してみることにした。
[手順](https://github.com/yksr-melt/Meltype/blob/main/docs/LINUX.md#ubuntu--debian "インストール -- Ubuntu / Debian")は以下の通り apt リポジトリ定義を作成して行う。

```bash
sudo install -d -m 0755 /etc/apt/keyrings # keyrings ディレクトリがない場合
curl -fsSL https://pkg.meltype.moe/apt/meltype-archive-key.asc | sudo tee /etc/apt/keyrings/meltype-archive-key.asc >/dev/null
sudo chmod 0644 /etc/apt/keyrings/meltype-archive-key.asc # 権限設定が必要な場合のみ
sudo tee /etc/apt/sources.list.d/meltype.sources >/dev/null <<'EOF'
Types: deb
URIs: https://pkg.meltype.moe/apt
Suites: stable
Components: main
Architectures: amd64 arm64
Signed-By: /etc/apt/keyrings/meltype-archive-key.asc
EOF
sudo aptitude update
sudo aptitude install meltype
```

~~GitHub Pages って apt/aptitude のリポジトリとして使えるんだね。
まぁ，静的ファイルのやり取りだけなら行けるか。~~

{{< div-box type="markdown" >}}
**【2026-12-16 追記】**

リポジトリの場所が変わった。
念のため公開鍵も取り直したほうがいいかも。
{{< /div-box >}}

私は input method のフレームワークとして [Fcitx 5 を使ってる]({{< ref "/remark/2024/06/upgrade-ubuntu-24_04-lts.md#fcitx5" >}} "Fcitx 5 を導入する")ので「Fcitx の設定」で [Meltype] を選択する。

{{< fig-img src="./setting-fcitx5.png" title="Fcitx 5 設定画面" link="./setting-fcitx5.png" width="934" >}}

念のため [Mozc] は残す。
上部バーのキーボードアイコンで [Meltype] を選択すれば切り替わる。

{{< fig-img src="./select-im.png" title="IM 選択" link="./select-im.png" >}}

[Meltype] の設定はアプリドロワーにある「Meltype の設定」を起動する。
単語登録もこの設定画面から行える。

{{< fig-img src="./setting-meltype.png" title="Meltype 設定画面" link="./setting-meltype.png" width="1005" >}}

[Mozc] のユーザ辞書をエクスポートしたファイルを [Meltype] に取り込める。
素晴らしい！ なお [Meltype] ユーザ辞書の「分類」は単純に絞り込みのキーワードとしてのみ使ってるようなので，「名詞」みたいな品詞分類ではなく，自分が検索しやすい名前を付けるとよい。

使い勝手はまぁまぁかな。
いや，長年の癖で IM の切り替えをほとんど無意識でやってるため，日本語変換モードで英単語を入力することにまだ慣れないのだ。
それでも，ほとんどの場合で変換キーを押さずに文章入力を継続できるのは，かなり気持ちがいい。
これ，慣れたら戻れなくなるんじゃないだろうか。

そのうち Windows 版も入れようか...

## ブックマーク

- [Release Meltype for Android 0.1.0-preview.1（プレビュー） · yksr-melt/Meltype](https://github.com/yksr-melt/Meltype/releases/tag/android-v0.1.0-preview.1)
- [ニューラルかな漢字変換システム「Zenzai」の開発  |  さくらのナレッジ](https://knowledge.sakura.ad.jp/42901/)
- [ニューラルかな漢字変換エンジン「Zenzai」をazooKey on macOSに搭載します](https://zenn.dev/azookey/articles/ea15bacf81521e)
- [fcitx5の公式から見る2026年の設定事情](https://blazechariot.netlify.app/blog/fcitx5-settings-2026/)

[記事]: https://gigazine.net/news/20261201-meltype/ "PCの半角・全角キーを不要とするべく生み出された新感覚IME「Meltype」、英語を自動認識して半角のままにしてくれるし入力中にライブ変換もしてくれる - GIGAZINE"
[Meltype]: https://meltype.moe/ "Meltype"
[Mozc]: https://github.com/google/mozc "GitHub - google/mozc: Mozc - a Japanese Input Method Editor designed for multi-platform"

## 参考

{{% review-paapi "4295013498" %}} <!-- Linuxシステムの仕組み -->
{{< linkcard "fcdff433aff55873cb56b6d9ce8fbb636e359514" >}} <!-- カーニハンのUNIX回顧録 -->
