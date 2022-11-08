開発のメモを書いていきます。

### コンソールコマンド

`flutter analyze` .. info, warningのチェック。Push前に行うと良い。
`dart fix --apply` .. info, warningの指摘で自動的に解決できるものを対処してくれる。

### 教えてもらったこと

* `git hook` .. gitを利用する際に自動的にスクリプトを実行させることが可能とのこと
* アイテムのマージンを設定する際にはSizeBoxなどを間に挟むと良い
* ListView のアイテム間のマージンを設定するためには、ListView.separatedを使用し、Dividerを設定する箇所でSizedBoxを設定すると良い
