# ZeroDay Heist 2026

## 概要
* 脆弱性の種類: 主にURL Fetch
* 使用したツール: 無し

## 解法の手順
1. まずWebサイトにアクセスして、ソースコードを確認した。
2. すると、`<!-- secret.txt -->` という怪しいコメントを発見。
3. URLの末尾に `/secret.txt` をつけてアクセスしたらフラグが出た。

```bash
curl [http://mercury.picoctf.net](http://mercury.picoctf.net):XXXXX/secret.txt
```

##　感想・反省