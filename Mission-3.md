# 【仕様】
- `GET /admin/movies/new` でmoviesの新規登録画面を表示する
- 一般的なフォーム送信で実装する
- カラム名は日本語に直して出力する。下記のカラムと表記の対応を参照すること
- 画像はそのまま受け取りたいがアップロードする先がすでにあるという想定でURLを受け取る
- descriptionは改行を許容する
- is_showingはチェックボックスのon/offで受け取る
- `POST /admin/movies` は新規登録フォーム送信先
- エラーが発生した場合はフォームに戻しその旨をflashメッセージで表示する
- エラー処理を行い、Railsが標準で出力するエラー画面を出さない
- 例: タイトルの重複・DBエラー・原因不明のエラー


## やる事

- [x] ルーティング作成
- [ ] フォーム作成
- [ ] カラム名の修正
- [ ] 自分で確認用にseedも作りたいかも
- [ ] バリデーション作成（viewsかモデルかも決める）
- [ ] コントローラー作成（エラー処理）


# ログ

今回は `movies`　モデルの内容そのままだからフォームも `form_with` を使用

参考リンク：
[フォーム\(form\) \| Railsドキュメント](https://railsdoc.com/form#form_with)

下記を参考に始めて `form_with` を使ってみる

```
モデルを指定してフォームを生成(form_for的な使い方)
<%= form_with model: Post.new do |form| %>
  <%= form.text_field :title %>
<% end %>
# <form action="/posts" method="post" data-remote="true">
# <input type="text" name="post[title]">
# </form>
```

フォーム欄は5つ。
映画タイトル＋公開年＋上映中か（）＋概要＋画像URL。

> 画像はそのまま受け取りたいがアップロードする先がすでにあるという想定でURLを受け取る

って事は文字列で受け取るとする。

> descriptionは改行を許容する

はtext-areaを想定。

> is_showingはチェックボックスのon/offで受け取る

これはどういう意味だろう。figma見る感じだとチェックボックスではない様に見えるが、、、、、。
とりあえずどっちかで1か0をDBに保存しようって事だな。どこで変換するか。フォームの送信だから、viewsでやった方がいいのかな。