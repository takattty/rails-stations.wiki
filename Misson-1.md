# 【仕様】
- `GET /movies` で映画一覧のページを返す
  - レスポンスはJSONではなくHTML
  - moviesテーブルにある要素を絞り込みせずすべて表示する
  - 映画のタイトル・画像を表示する

## やる事リスト

- [x] `/movies`　のmodelファイルを作成
- [x] `/movies`　のcontrollerファイルを作成
- [x] `/movies`　のviewsファイルを作成


image部分は、`assets/images/` に用意するかDBにパスだけ入れるか問題。

参考リンク：
[【Ruby on Rails】画像は public と app/assets/images のどちらに設置すべき？ \- きゃまなかのブログ](https://techblog.kyamanak.com/entry/2017/10/13/003818)

> 自分が見つけた違いは 3 つです。（他にもあるかも）

> 画像を読み込む際のパス

> ブラウザのキャッシュ対策

> production モードで使える CSS プロパティ

> 特に大きかったのは、app/assets ディレクトリに画像を設置した場合、アセットパイプラインの対象となり、色々な恩恵を受けることができることです。

> アプリケーション自身が保有するアセットの置き場として奨励されていますし、app/assets/images ディレクトリに画像を設置するのが正しいのではないかと思いました。

> 特に理由がない場合は、app/assets/images ディレクトリに画像を設置することをお勧めします。


との事だったので、`/asset/images` に画像を用意して、それをhtmlで読み込もう。


# ログ

テストも書くぞ〜〜！っと思ってたけど、準備されてるな笑

なんか色々用意されてるぞ、、、。

```
MySQL [app_development]> desc movies;
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| id          | int          | NO   | PRI | NULL    | auto_increment |
| name        | varchar(160) | NO   | UNI | NULL    |                |
| year        | varchar(45)  | YES  |     | NULL    |                |
| description | text         | YES  |     | NULL    |                |
| image_url   | varchar(150) | YES  |     | NULL    |                |
| is_showing  | tinyint(1)   | NO   |     | NULL    |                |
| created_at  | datetime     | NO   |     | NULL    |                |
| updated_at  | datetime     | NO   |     | NULL    |                |
+-------------+--------------+------+-----+---------+----------------+
8 rows in set (0.002 sec)

MySQL [app_development]> select * from movies
    -> ;
Empty set (0.003 sec)

MySQL [app_development]> 
```

モデルはない。コントローラーもない。シードもない。

> このRailwayでは、どこのファイルに書くのかは自分で考えましょう。場合によっては、自分で作成が必要なことがあります。オーソドックスなRailsの仕様に合わせてください。

これはそういう意味か。なるほど。


一旦作ってcommitしたけど、これはテストしていないな、、、。
```
-> % git commit -m "done misson1"      
execute in local
yarn run v1.22.11
$ techtrain-railway hook:pre-commit

 ╭─────────────╮
 │    Tests: 0 │
 │   Passes: 0 │
 │ Failures: 0 │
 ╰─────────────╯


クリアおめでとうございます！次の問題に進んでください。
Done in 6.01s.
```

直接テスト実行

```
root@141a56da5a37:/app# bundle exec rspec spec/station01/movies_controller_spec.rb
FFF
```

出来た

```
root@141a56da5a37:/app# bundle exec rspec spec/station01/movies_controller_spec.rb
...

Finished in 0.37961 seconds (files took 2.41 seconds to load)
3 examples, 0 failures
```

2回目のcommitで、表示変わった
```
-> % git commit -m "modify movie files"
execute in local
yarn run v1.22.11
$ techtrain-railway hook:pre-commit

 ╭─────────────╮
 │    Tests: 7 │
 │   Passes: 5 │
 │ Failures: 2 │
 ╰─────────────╯
```
