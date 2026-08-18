# ひなた製菓 販売管理システム（ログイン付き・研修用ダミーサイト）

👉 **https://yudaiishii585.github.io/csv-download-test-login/**

[csv-download-test](https://github.com/yudaiishii585/csv-download-test) と同じ画面・同じデータに、
ログイン画面を追加したバージョン。

- ログイン: ID `hinata` ／ パスワード `hinata001`（login.htmlのヒント欄にも表示）
- ログイン状態は `sessionStorage` で保持（タブを閉じると解除）
- `index.html` は未ログインだと自動的に `login.html` にリダイレクトされる
- ヘッダーの「ログアウト」でセッションを解除できる

認証はすべてブラウザ側の判定（サーバーなし）。本物のログインではなく、
「自動化スクリプトにログイン処理を書かせる」練習用の仕掛け。

## 中身

```
login.html   ログイン画面
index.html   売上データ抽出画面（ログイン必須）
data.js      ダミーデータの生成とCSV組み立て（元サイトと同じ）
style.css    元サイトと同じ（ログイン画面用のクラスは元から用意されていた）
```

ローカルで動かす場合:

```bash
npx serve .
```
