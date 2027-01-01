+++
title = "今日は素数？"
date =  "2026-12-31T13:47:01+09:00"
description = "次に大晦日が素数になるのは2029年らしい。"
isCJKLanguage = true
image = "/images/attention/go-logo_blue.png"
tags = [ "programming", "golang", "prime-number", "math", "algorithm" ]
pageType = "text"

[scripts]
  mathjax = true
  mermaidjs = false
+++

Bluesky の TL に

{{< fig-gen >}}
<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:irbs65sb3tkwv7zfwbh42q7r/app.bsky.feed.post/3n5w33hf7ax26" data-bluesky-cid="bafyreibzkhru2mrhhi24pwvjdxmdbdh5dq2cum5fqeszjrkcncgmddur5m" data-bluesky-embed-color-mode="system"><p lang="en">今日 20261231 は素数なのでがんばろう</p>&mdash; Haruhiko Okumura (<a href="https://bsky.app/profile/did:plc:irbs65sb3tkwv7zfwbh42q7r?ref_src=embed">@okumura.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:irbs65sb3tkwv7zfwbh42q7r/post/3n5w33hf7ax26?ref_src=embed">2026年12月31日 6:05</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>
{{< /fig-gen >}}

というポストが流れてきて，「そういえば奥村晴彦さんって素数判定の記事を書いておられたな」と思い出した。

- [素数の判定]

この中に日付を `YYYYMMDD` の数字列にして素数判定を行っているコードがある。
これか！？

奥村晴彦さんの記事は Python で書かれているので，今回はこれを [Go] で書き直してみる。

## ProbablyPrime() メソッドを使う方法

で，いきなり横着をしてしまうが，[Go] 標準の [`math/big`] パッケージにそのものズバリな [`big`][`math/big`]`.Int.ProbablyPrime()` メソッドがある。
こんな感じに書ける。

```go {hl_lines=[15]}
//go:build ignore

package main

import (
	"fmt"
	"math/big"
	"time"
)

func main() {
	dt := time.Now()
	n := int64(dt.Year())*10000 + int64(dt.Month())*100 + int64(dt.Day()) // YYYYMMDD形式の数値に変換
	result := "は素数ではない"
	if big.NewInt(n).ProbablyPrime(0) { // 2^64 未満の自然数であれば正確に判定可能
		result = "は素数である"
	}
	fmt.Println(n, result)
}
```

これを実行すると

```text
$ go run sample1a.go
20261231 は素数である
```

と表示される。

厳密に言うと [`big`][`math/big`]`.Int.ProbablyPrime()` メソッドは素数か否かを「推定」するメソッドだが $2^{64}$ 未満の自然数であれば完全に正しく判定することが保証されている。

{{< fig-quote type="markdown" title="big package - math/big" link="https://pkg.go.dev/math/big" lang="en" >}}
ProbablyPrime reports whether x is probably prime, applying the Miller-Rabin test with n pseudorandomly chosen bases as well as a Baillie-PSW test.

[...]

ProbablyPrime is 100% accurate for inputs less than 2⁶⁴. See Menezes et al., Handbook of Applied Cryptography, 1997, pp. 145-149, and FIPS 186-4 Appendix F for further discussion of the error probabilities.

ProbablyPrime is not suitable for judging primes that an adversary may have crafted to fool the test.
{{< /fig-quote >}}

引用にある通り「`ProbablyPrime` は，攻撃者がテストを欺く目的で意図的に作り出した素数の判定には向かない」そうなのでご注意を。
まぁ，暗号で使うような巨大な素数の判定には使えない，ということやね。

## 素朴な実装例

これで終わりでは面白くないので，[奥村晴彦さんの記事][素数の判定]の流れに沿って，まずはいちばん素朴な「2から順に割ってみる」実装を書いてみよう。

```go
package primedate

// counter1 generates a sequence of numbers from 2 up to max-1 and applies the yield function to each number.
// If yield returns false, the iteration stops.
func counter1(max int64) func(func(int64) bool) {
	return func(yield func(int64) bool) {
		n := int64(2)
		for n < max {
			if !yield(n) {
				return
			}
			n++
		}
	}
}

// IsPrime1 checks if the given number n is a prime number with iterator counter1.
func IsPrime1(n int64) bool {
	if n < 2 {
		return false
	}
	for i := range counter1(n) {
		if n%i == 0 {
			return false
		}
	}
	return true
}
```

[奥村晴彦さんの記事][素数の判定]で書かれている Python コード

{{< fig-quote class="nobox" type="markdown" title="素数の判定" link="https://d.hatena.ne.jp/ogomr/20130106/1357443664" >}}
```python {hl_lines=[4]}
def isprime(n):
    if n < 2:
        return False
    for i in range(2, n):
        if n % i == 0:
            return False
    return True
```
{{< /fig-quote >}}

の中の `range(2, n)` に相当する構文は [Go] にはないので，$[2,n)$ の範囲の整数を生成するイテレータ関数 `counter1(n)` を作って代用している。
これを使って100以下の素数を数え上げてみよう。

```go {hl_lines=[13]}
//go:build ignore

package main

import (
	"fmt"
	"primedate"
)

func main() {
	plist := []int{}
	for n := range 100 { // range over integers [0, 100)
		if primedate.IsPrime1(int64(n + 1)) {
			plist = append(plist, n+1)
		}
	}
	fmt.Println(plist)
}
```

これを実行するとこんな感じになる。

```text
$ go run sample2a.go
[2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 73 79 83 89 97]
```

[Wikipedia][素数の一覧] を見ると，100以下の素数は

> 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97

となってるので，正しい出力になってるかな。

### ちょっとだけ最適化

[奥村晴彦さんの記事][素数の判定]に従って以下の最適化を入れてみる。

- 2以外の偶数は素数ではない（2以外は奇数でのみ調べればOK）
- $\sqrt{n}$ 以下の整数で割り切れなければ素数である

コードはこんな感じ。

```go
package primedate

// isqrt calculates the integer square root of n using the Newton-Raphson method.
func isqrt(n int64) int64 {
	if n < 0 {
		return -1 // error for negative input
	}
	if n == 0 {
		return 0
	}
	x := n
	y := (x + 1) / 2
	for y < x {
		x = y
		y = (x + n/x) / 2
	}
	return x
}

// counter2 generates candidate prime numbers up to the integer square root of max.
// It yields 2 first, then yields odd numbers starting from 3 up to isqrt(max).
func counter2(n int64) func(func(int64) bool) {
	return func(yield func(int64) bool) {
		if n <= 2 {
			return
		}
		i := int64(2)
		if !yield(i) { // yield the first prime number 2
			return
		}
		i++
		max := isqrt(n) + 1
		for i < max {
			if !yield(i) { // yield the next candidate prime number
				return
			}
			i += 2
		}
	}
}

// IsPrime2 checks if the given number n is a prime number with iterator counter2.
func IsPrime2(n int64) bool {
	if n < 2 {
		return false
	}
	for i := range counter2(n) {
		if n%i == 0 {
			return false
		}
	}
	return true
}
```

イテレータ関数を最適化の条件に従って変更している。
なお `isqrt()` は整数の平方根を整数で返す関数である[^irt1]。

[^irt1]: 整数の平方根を整数で返すメソッドとしては，標準で [`big`][`math/big`]`.Int.Sqrt()` が用意されているが，ここでは[奥村晴彦さんの記事][素数の判定]に沿って [Newton-Raphson 法](https://ja.wikipedia.org/wiki/%E3%83%8B%E3%83%A5%E3%83%BC%E3%83%88%E3%83%B3%E6%B3%95 "ニュートン法 - Wikipedia")を用いている。

先ほどの `main()` 関数内の `primedate.IsPrime1()` を `primedate.IsPrime2()` に置き換えたものを実行すると，こんな感じになる。

```text
$ go run sample2b.go
[2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 73 79 83 89 97]
```

というわけで，こちらも問題なさそうである。

最初のサンプルの [`big`][`math/big`]`.Int.ProbablyPrime()` メソッドを `primedate.IsPrime2()` 関数に置き換えてみよう。

```go {hl_lines=[15]}
//go:build ignore

package main

import (
	"fmt"
	"primedate"
	"time"
)

func main() {
	dt := time.Now()
	n := int64(dt.Year())*10000 + int64(dt.Month())*100 + int64(dt.Day()) // YYYYMMDD形式の数値に変換
	result := "は素数ではない"
	if primedate.IsPrime2(n) {
		result = "は素数である"
	}
	fmt.Println(n, result)
}
```

これを実行すると

```text
$ go run sample1b.go
20261231 は素数である
```

と同じ結果になった。
よしよし。

## 次に大晦日が素数になるのはいつ？

ところで「大晦日が素数になるなんて結構レアじゃね？」と思ったので，確かめてみることにした。
とりあえず，期間を今世紀に限定して調べてみる。

```go
//go:build ignore

package main

import (
	"fmt"
	"primedate"
)

func main() {
	y := int64(2001)
	for y <= int64(2100) {
		n := y*10000 + 1231
		if primedate.IsPrime2(n) {
			fmt.Println(n, "は素数である")
		}
		y++
	}
}
```

イテレータを組むのが面倒なので安直なコードにしている。
これを実行すると，こんな感じ。

```text
$ go run sample3.go
20051231 は素数である
20191231 は素数である
20201231 は素数である
20221231 は素数である
20261231 は素数である
20291231 は素数である
20371231 は素数である
20551231 は素数である
20611231 は素数である
20731231 は素数である
20941231 は素数である
20981231 は素数である
```

次に大晦日が素数になるのは2029年らしい。
100年のうち12回起こるんなら，そこそこレアか？

## ブックマーク

- [GitHub - t1sk3/eulerlib](https://github.com/t1sk3/eulerlib)
- [GitHub - h5law/primality: A Go library for checking whether an integer is prime or not, using either the AKS or Miller-Rabin algorithms.](https://github.com/h5law/primality)

[素数の判定]: https://okumuralab.org/~okumura/python/prime.html "素数の判定"
[素数の一覧]: https://ja.wikipedia.org/wiki/%E7%B4%A0%E6%95%B0%E3%81%AE%E4%B8%80%E8%A6%A7 "素数の一覧 - Wikipedia"
[Go]: https://go.dev/ "The Go Programming Language"
[`math/big`]: https://pkg.go.dev/math/big "big package - math/big - Go Packages"

## 参考図書

{{< linkcard "9e8d8f717b1d1d85b0da7f07cb10a83b78d4227f" >}} <!-- プログラミング言語Go -->
{{< review-paapi "B0CFL1DK8Q" >}} <!-- Go言語 100Tips -->
{{< review-paapi "B0DNYMMBBQ" >}} <!-- Go言語で学ぶ並行プログラミング -->
{{< linkcard "f1909e5add61523d0ce6d739b1581da33dba372c" >}} <!-- ［改訂第10版］LaTeX美文書作成入門 奥村晴彦 -->
{{< linkcard "d73343f1b7295cb9a68a11ac76253c283446dab5" >}} <!-- ［改訂新版］C言語による標準アルゴリズム事典 奥村晴彦 -->
