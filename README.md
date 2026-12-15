# cf-test1

Cloudflare CLI (cf) で Workers にスタティックなコンテンツをデプロイする練習。

## 注意

「cf で Cloudflare Pages にコンテンツをデプロイ」する方法は無くて
全部 Workers になる。

`cf pages --help`で`cf pages deploy <dir>`は出てくるけど、実際に実行すると

```console
$ cf pages deploy ./public

🍊☁️  cf · v1.1.0
─────────────────
Legacy Pages is not supported in `cf`. To deploy to the new version of Pages on Workers, use `cf deploy` instead.
```

と言われるので`cf deploy <dir>`を使う。

とはいうものの static コンテンツだけなら
Pages と Workers の
コストは変わらない。

## 実行

まず
[Cloudflare CLI をインストールする](https://developers.cloudflare.com/cf/get-started/)。

それから

```sh
cf auth login

# デプロイ
cf deploy ./public
## `https://cf-test1.<subdomain>.workers.dev/` として
## デプロイされる

# 削除
cf workers delete --worker cf-test1
## 削除時には明確にworker名の指定が要る
```

## TODO

`cloudflare.config.ts`
の
`worker.name`
で、worker 名を固定できるらしいので試す  
⇒ ちゃんと npm パッケージにしないとダメみたい  
⇒ こんな感じでいける

```ts
export default {
	worker: {
		compatibilityDate: "2026-12-07",
		name: "好きな名前"
	}
};
```
