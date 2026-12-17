+++
title = "Ubuntu 26.10 へのアップグレード"
date =  "2026-12-16T15:43:37+09:00"
description = "OpenSSH with GSS-API Support / Sequoia-PGP の導入と APT / サードパーティ・パッケージの対応状況"
isCJKLanguage = true
image = "/images/attention/tools.png"
tags = [ "ubuntu", "linux", "tools", "install", "ppa", "security", "cryptography", "openssh", "gnupg", "openpgp", "sequoia-pgp" ]
pageType = "text"

[scripts]
  mathjax = false
  mermaidjs = false
+++

予定通り10月にリリースされた [Ubuntu] 26.10 であるが 26.04 LTS からのアップグレードが遅れていた。

- [Ubuntu 26.10 release notes](https://documentation.ubuntu.com/release-notes/26.10/)
- [Upgrades from Ubuntu 26.04 LTS to Ubuntu 26.10 now enabled](https://discourse.ubuntu.com/t/upgrades-from-ubuntu-26-04-lts-to-ubuntu-26-10-now-enabled/92975)
- [Ubuntu 26.10 リリースノート](https://ubuntu-release-notes-i18n.readthedocs.io/ja/latest/26.10/) : 非公式日本語訳

ようやく通知が来たのでアップグレードを始められる。

{{< fig-img src="./notify.png" title="Ubuntu 26.10 のアップグレードが利用可能です" link="./notify.png" width="723" >}}

{{< fig-img src="./release-note.png" title="リリースノート" link="./release-note.png" width="601" >}}

アップグレード自体は全く問題なく終了。
さすが時間をかけただけある（笑）

```text
$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 26.10
Release:        26.10
Codename:       stonking
```

「LSB ってなに？」と AI に訊いたのだが，LSB (Linux Standard Base) は Linux ディストリビューション間の互換性を確保するための標準規格で，特に古いアプリケーション・バイナリで必要なことがあるらしい。
別になくてもいいよ，と AI に言われたのでスルーする。

今回はセキュリティ・ツール周りで大きな変更があるようだ。
気になる部分だけピックアップしてみる。

## OpenSSH with GSS-API Support

アップグレード作業では，今までの [OpenSSH] が削除され "OpenSSH with GSS-API Support" なるものがインストールされた。
これは GSSAPI/Kerberos 認証対応版らしい。

{{< fig-quote type="markdown" title="OpenSSH split between two packages | Ubuntu 26.10 release notes" link="https://documentation.ubuntu.com/release-notes/26.10/#openssh-split-between-two-packages" lang="en">}}
OpenSSH in Ubuntu Server 26.10 has been split into two source packages: [openssh](https://launchpad.net/ubuntu/+source/openssh) and [openssh-gssapi](https://launchpad.net/ubuntu/+source/openssh-gssapi). The main difference between them is that [openssh](https://launchpad.net/ubuntu/+source/openssh) produces binary packages **without GSSAPI/Kerberos support**. That support has been moved to [openssh-gssapi](https://launchpad.net/ubuntu/+source/openssh-gssapi).
{{< /fig-quote >}}

バージョンを見てみるか。

```text
$ ssh -V
OpenSSH_10.5p1 Ubuntu-gssapi-1ubuntu3.1, OpenSSL 4.0.3 29 Sep 2026
```

[OpenSSH] も [OpenSSL] も，相変わらずマイナー・バージョン番号が微妙に古いのがやれやれな感じだが，適切にバックポート・パッチが入っていると期待しよう。
ホンマにこの辺どうにかならん？ 生成 AI (エージェント) の高機能化でセキュリティ・リスクが上がってるご時世に公式バージョンと乖離してるのは感心せんねぇ。

鍵生成のコマンドラインは

```text
$ ssh-keygen --help
unknown option -- -
usage: ssh-keygen [-q] [-a rounds] [-b bits] [-C comment] [-f output_keyfile]
                  [-m format] [-N new_passphrase] [-O option]
                  [-t ecdsa|ecdsa-sk|ed25519|ed25519-sk|mldsa44-ed25519|rsa]
                  [-w provider] [-Z cipher]
...
```

となっていて PQC (Post-Quantum Cryptography; 耐量子計算機暗号) には対応しているようだが，既定は

```text
$ ssh-keygen
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/username/.ssh/id_ed25519):
```

と EdDSA (`ed25519`) になっている。

## Sequoia-PGP の導入と APT

今回いちばん驚いたのがこれ。

```text
$ sq version
sq 1.4.0
using sequoia-openpgp 2.4.0
with cryptographic backend OpenSSL 4.0.1
```

これもバージョンが微妙に古い気がするが，どうやら [Sequoia-PGP] がメインリポジトリに入ったようだ。
何ごとかと思ったが，パッケージ管理の APT の電子署名検証を [Sequoia-PGP] に切り替えたらしい。

{{< fig-quote type="markdown" title="An oxidized OpenPGP | Ubuntu 26.10 release notes" link="https://documentation.ubuntu.com/release-notes/26.10/#an-oxidized-openpgp" lang="en">}}
Ubuntu 26.10 adopts the Rust-based Sequoia PGP into the main archive, providing an officially supported, modern, and memory-safe OpenPGP implementation.

The goal is for Sequoia PGP to become Ubuntu’s default OpenPGP toolchain, with `sq` and `sqv` serving as counterparts to the traditional `gpg` and `gpgv` utilities, respectively. By adopting Sequoia, Ubuntu can maintain OpenPGP interoperability while moving its core implementation toward a more maintainable and memory-safe foundation.
{{< /fig-quote >}}

引用にあるように Ubuntu 側は [Sequoia-PGP] を Ubuntu のデフォルトの OpenPGP ツールチェーンにすることを目標にしている。

現在 OpenPGP 周辺は [RFC 9580] として新たに標準化されたバージョンと [LibrePGP] に乖離していて[^op1]，困ったことに OpenPGP のリファレンス実装であった筈の [GnuPG] は [LibrePGP] 側なのである。
端的に言って非常に面倒くさいことになっている。
なんでこんなお家騒動みたいなことになってるんだか。
これのせいで私は OpenPGP について真面目に追いかけるのをやめている。

[^op1]: ものすごく簡単に言うと [LibrePGP] は V5 パケットバージョンをベースにした仕様だが [RFC 9580] は V5 パケットを事実上捨てて V6 パケットを定義してしまっている。PQC を含む新しい暗号アルゴリズムは V5 または V6 パケットに格納されるため，ここで仕様に乖離が生じる。

そしたらこれである。

とはいえ [GnuPG] が [Ubuntu] から消えたわけではなく 26.10 にも存在している。
でもこれ 2.4 系なんだよなぁ。

```text
$ gpg --version
gpg (GnuPG) 2.4.9
libgcrypt 1.12.2
Copyright (C) 2025 g10 Code GmbH
License GNU GPL-3.0-or-later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Home: /home/username/.gnupg
サポートしているアルゴリズム:
公開鍵: RSA, ELG, DSA, ECDH, ECDSA, EDDSA
暗号方式: IDEA, 3DES, CAST5, BLOWFISH, AES, AES192, AES256,
      TWOFISH, CAMELLIA128, CAMELLIA192, CAMELLIA256
ハッシュ: SHA1, RIPEMD160, SHA256, SHA384, SHA512, SHA224
```

ちなみに 2.4 系は以前からの[予告](https://lists.gnupg.org/pipermail/gnupg-announce/2025q4/000500.html "[Announce] GnuPG 2.5.16 released")通り，今年6月いっぱいでサポートを終了している（現在は 2.5 系が安定バージョン）。
[Ubuntu] はサポートの切れたバージョンを提供し続けているわけだ。

[GnuPG] 2.4 系と現行の 2.5 系の最大の違いは PQC サポートの有無で，この PQC 実装方式こそが OpenPGP 側との最大の差異でもある。
おそらく [Ubuntu] は (理由は知らないが) [GnuPG] の PQC サポートを嫌って [Sequoia-PGP] に切り替えようとしているのではないだろうか（憶測）。
ユーザにとっては迷惑千万な話である。

ちなみに，みんな大好き git の電子署名は [GnuPG] のコマンド体系に依存しているため，簡単に [Sequoia-PGP] に置き換えれない[^c1]。

また，私自身は [Sequoia-PGP] の実装を（今のところは）あまり信用していない。
[GnuPG] で長年悩まされてきたサイドチャネル攻撃などに，どの程度の耐性があるか全く分からない（これは現行 PQC 標準の実装についても同じだが。[GnuPG] 実装は長年，暗号技術専門家の研究対象のひとつになっている）。
[Ubuntu] の `sq`/`sqv` 実装で，[バックエンド](https://docs.rs/crate/sequoia-openpgp/latest/source/README.md "sequoia-openpgp 2.6.0 - Docs.rs")を既定の Nettle ではなく [OpenSSL] を使っているのも気になるところだ。

さらに言えば，2024年の時点で資金不足により[外部のセキュリティ監査を受けていない](https://sequoia-pgp.org/status/ "Status")と言っているが，それからどうなっているのだろう。

[^c1]: コマンド体系を [GnuPG] と合わせるための [chameleon](https://github.com/vgisclabs/sequoia-chameleon-gnupg "GitHub - vgisclabs/sequoia-chameleon-gnupg") というプロジェクトもあるのだが，完全互換というわけではないため，実務には使えなさそうである。なお [Sequoia-PGP] 公式プロジェクトである sq-git は git を置き換えるものではなく [GnuPG] 署名を検証するためのツールらしい。

不安は尽きないが，いずれ [Sequoia-PGP] も使えるようにならないといけないんだろうなぁ。
面倒臭い...

## サードパーティ・パッケージの対応状況

以下は私が利用しているサードパーティ・リポジトリのパッケージの対応状況の覚え書きである。

- [x] [PPA] 版 [Git]
  - [Git stable releases : “Ubuntu Git Maintainers” team](https://launchpad.net/~git-core/+archive/ubuntu/ppa)
- [x] [GitHub CLI]
    - [Installing gh on Linux and BSD](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)
- [ ] [NodeSource] 版 [Node.js] ← 何故か LTS 版用のバイナリしかない
  - [Node.js Distributions](https://nodesource.com/products/distributions)
    - [v24]({{< ref "/release/2025/05/nodejs-v24-is-released.md" >}} "Node.js v24 がリリースされた") LTS 版を選択
- [ ] [pgAdmin 4]
  - [Download](https://www.pgadmin.org/download/pgadmin-4-apt/) ← `apt update` でワーニングが出るため保留中
- [x] [VS Code]
  - [Running Visual Studio Code on Linux](https://code.visualstudio.com/docs/setup/linux)
- [x] [xtradeb applications](https://launchpad.net/~xtradeb/+archive/ubuntu/apps "xtradeb applications : “xtradeb packaging” team")
  - [Ungoogled Chromium]
  - [KeePassXC]
- [x] [Meltype]
  - [Meltype for Linux](https://github.com/meltype/Meltype/blob/main/docs/LINUX.md#ubuntu--debian)
- [x] [Task]
  - [Installation](https://taskfile.dev/docs/installation)

[Ubuntu]: https://www.ubuntu.com/ "The leading operating system for PCs, IoT devices, servers and the cloud | Ubuntu"
[PPA]: https://launchpad.net/ubuntu/+ppas "Personal Package Archives : Ubuntu"
[Sequoia-PGP]: https://sequoia-pgp.org/ "Sequoia-PGP"
[GnuPG]: https://gnupg.org/ "The GNU Privacy Guard"
[OpenSSH]: https://www.openssh.com/
[OpenSSL]: https://www.openssl.org/
[Git]: https://git-scm.com/
[KeePassXC]: https://keepassxc.org/ "KeePassXC Password Manager"
[NodeSource]: https://github.com/nodesource
[Node.js]: https://nodejs.org/
[pgAdmin 4]: https://www.pgadmin.org/ "pgAdmin - PostgreSQL Tools"
[VS Code]: https://code.visualstudio.com/ "Visual Studio Code - Code Editing. Redefined"
[Ungoogled Chromium]: https://github.com/ungoogled-software/ungoogled-chromium "ungoogled-software/ungoogled-chromium: Google Chromium, sans integration with Google"
[Remmina]: https://www.remmina.org/ "Remmina remote desktop client - Remmina"
[GitHub CLI]: https://cli.github.com/ "GitHub CLI"
[RFC 9580]: https://datatracker.ietf.org/doc/html/rfc9580 "RFC 9580 - OpenPGP"
[LibrePGP]: https://librepgp.org/ "LibrePGP"
[Meltype]: https://meltype.moe/ "Meltype"
[Task]: https://taskfile.dev/ "Task: The Modern Task Runner"

## 参考

{{% review-paapi "4295013498" %}} <!-- Linuxシステムの仕組み -->
{{% review-paapi "B01MS6RPN2" %}} <!-- シリコンパワー USBメモリ 8GB USB3.1 -->
