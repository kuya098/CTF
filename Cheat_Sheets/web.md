# Web Cheat Sheet

自分専用のCTFのwebのナレッジベース兼チートシート。
「仕組みから理解する」「自力で再現できる」を目標にストックしていく。

---

## 🛠️ 基本の偵察・巡回コマンド
困ったらまずはここから確認する。

F12でデベロッパーモード起動
- Elements
- Source
- Network
- Application(local storage, session storage, cookies)

URLの後ろにつけて確認
- /robots.txt
- /.htaccess(Apache2の場合)

## 有用なツール・サイト
### Burp Suite
リクエストを止めて書き換えたりできる
### CyberChef
デコード時に使える。読めない文字を見つけたらとりあえず突っ込んでみる。詳細はdecode.mdへ

## ページ情報の取得
指定したURLのHTMLソースやヘッダーを取得
```bash
curl -v [http://example.com/](http://example.com/)
```

## SQLインジェクション(SQLi)
`' OR '1=1`や`' OR 1=1 ;--`などが鉄板

;を入れて二文以上実行させられる場合あり


## OSコマンドインジェクション
## ディレクトリトラバーサル (Path Traversal)
## XMLインジェクション
## JSONインジェクション
## ファイルアップロード
##