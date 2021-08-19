# 【仕様】
- `GET /movies` で映画一覧のページを返す
  - レスポンスはJSONではなくHTML
  - moviesテーブルにある要素を絞り込みせずすべて表示する
  - 映画のタイトル・画像を表示する

## やる事リスト

- [ ] `/movies`　のscaffoldを作成
- [ ] moviesテーブルの設計


### moviesテーブルの設計

- id
- title

一旦これくらいかな。


### `/movies`　のscaffoldを作成

```
bin/rails generate scaffold movie title:string

```

imageの部分だけど、`assets/images/` に用意するかDBにパスだけ入れるか問題。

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
