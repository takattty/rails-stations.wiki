# How to start development

```
docker compose build
docker compose run --rm web bundle install
docker compose up -d
docker compose exec web yarn install 
```

## webコンテナに入りたい時

```
docker compose exec サービス名 bash

// サービス名確認
docker compose ps

// または
docker exec -i -t conteiner_name bash

docker ps
```

## DB関連のコマンド

```
bin/rails db
bin/rails db:create

```


## railsテスト実行コマンド

```
// しっかりファイル名まで記入してあげる
bundle exec rspec spec/
```