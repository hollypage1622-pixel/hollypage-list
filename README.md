# 営業リスト（共有ページ）

営業担当者向けの共有ページ。`index.html` が `data.json`（台帳）を読み込んで表示する。

- 公開URL: https://hollypage1622-pixel.github.io/hollypage-list/
- 台帳の更新 = `data.json` を編集して push すれば、約1分でページに反映される（ページ側は読み込み時に最新を取得）。
- 送信済みの反映も同じ：該当 entry の `sent` を true、`sent_date` を入れて push。
- 新しいリストの追加：`data.json` の `lists` に要素を足すと、ページ上にタブが出る。
- ローカルの作業コピーは `~/workspace/hollypage-outreach/live-list/`（このリポジトリのクローンを兼ねる）。
- 利用者の切替：ヘッダーの「名前を変更」から 下田柊我（運営）／小島黎紀（営業担当） を選ぶ。選択は端末ごとのブラウザ（localStorage）に保存されるので、各自の端末で一度選べばよい。
