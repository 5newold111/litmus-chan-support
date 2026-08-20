# アプリのサポートページ

App Storeで公開しているアプリのサポートページを置いています。
GitHub Pagesで公開: https://5newold111.github.io/litmus-chan-support/

## 構成

```
/                     アプリの一覧（ハブ）
/ritomasu-chan/       リトマスちゃん
```

## アプリを追加するとき

1. `アプリ名/index.html` を追加する
2. ルートの `index.html` にリンクを1行足す
3. コミットしてpushすると、数分で反映される

## 中身の更新

リトマスちゃんのページの元ファイルは、アプリ側のリポジトリにあります。
`ThreeLists/SupportPage/index.html` を直したあと、次を実行すると同期されます。

```bash
./Scripts/publish-support.sh
```
