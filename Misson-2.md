# 【仕様】
- `GET /admin/movies` で現在登録されているmoviesの内容をすべて出力する
- レスポンスはJSONではなくHTML
- tableタグを利用して表形式で表示する
- 絞り込みせず全件出力する
- 各カラムを出力する
- 画面上ではカラム名を使わず下記の文言で表記する
- image_urlは"画像"というリンクテキストでリンク先を画像のURLにする
- is_showingはtrueのとき上映中、falseのとき上映予定と表記する

## やる事

- [x] tableタグの使い方を調べる
- [x] リンクテキストでリンク先を画像のURLにする
- [x] ルーティング作成
- [x] コントローラ作成
- [x] 画面作成

# ログ

先にルーティングから。
`movies` で被っちゃうから、 `admin` で名前空間を作っておく。

参考リンク：
[Rails のルーティング \- Railsガイド](https://railsguides.jp/routing.html#%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%81%AE%E5%90%8D%E5%89%8D%E7%A9%BA%E9%96%93%E3%81%A8%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0)

今後の`admin`関係はこっちにルーティングまとめて、controllerも`admin/`に作成する。


今回は同じモデルを使用するので、作成などのタスクはなし。多分viewsファイル触るのが多い。

最初はこんな感じでテスト
```
controller
movies = [{"id" => 1, "name" => "hoge", "year" => 1997, "is_showing" => 1, "description" => "hogehoge", "image_url" => "localhost:3000", "created_at" => "1008", "updated_at" => "1009" }]
@movies = movies

erb
<table>
  <tr>
    <th>ID</th>
    <th>映画タイトル</th>
    <th>公開年</th>
    <th>上映中か</th>
    <th>概要</th>
    <th>画像URL</th>
    <th>作成日時</th>
    <th>更新日時</th>
    <th></th>
  </tr>
<% @movies.each do |movie| %>
  <tr>
    <td><%= movie["id"] %></td>
    <td><%= movie["name"] %></td>
    <td><%= movie["year"] %></td>
    <td><%= movie["is_showing"] == 1 ? "上映中" : "上映予定" %></td>
    <td><%= movie["description"] %></td>
    <td><%= link_to "画像", movie["image_url"] %></td>
    <td><%= movie["created_at"] %></td>
    <td><%= movie["updated_at"] %></td>
  </tr>
<% end %>
</table>

```

1 = true = 上映中
2 = false = 上映予定
条件分岐をどこでやるかだね。表示に関する事だから、erbでやりたいな。


```
<td><%= movie["is_showing"] == 1 ? "上映中" : "上映予定" %></td>
```

これで行けた！！！！


```
-> % git commit -m "modify admin/movies files"
execute in local
yarn run v1.22.11
$ techtrain-railway hook:pre-commit

 ╭─────────────╮
 │    Tests: 7 │
 │   Passes: 7 │
 │ Failures: 0 │
 ╰─────────────╯

 ✓ 200を返すこと
 ✓ HTMLを返すこと
 ✓ HTMLの中にはtableタグがあること
 ✓ HTMLの中にはmoviesテーブルの件数と同じだけのデータがあること
 ✓ HTMLの中にはtrue/falseが含まれないこと
 ✓ moviesテーブルのname,year,descriptionカラムが表示されていること
 ✓ moviesテーブル内のimage_urlが画像として表示されていること

クリアおめでとうございます！次の問題に進んでください。
Done in 5.46s.
```


おけい〜〜〜。

ただちょっと気になるのは、

>image_urlは"画像"というリンクテキストでリンク先を画像のURLにする

とあるので、

```
<%= link_to "画像", movie["image_url"] %>
```

っていう実装にならないのか気になる。
これだとちゃんと、”画像”っていう文字がリンクになってるし、リンク先は画像のURLになってる
