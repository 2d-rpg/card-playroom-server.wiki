Welcome to the card-playroom-server wiki!

actix-webの[サンプルコード](https://github.com/actix/examples)

## セットアップ手順

vscodeで`Reopen in Container`する

`.env`ファイルに`DATABASE_URL=postgres://admin:admin@db/mydb`を追加．

`diesel`のセットアップを行う．

```bash
root# diesel setup
root# diesel migration generate create_rooms # 既にある作成済みの場合は必要なし
```

`up.sql`に以下を追記．

```sql
CREATE TABLE rooms (
  id   SERIAL  PRIMARY KEY,
  name VARCHAR NOT NULL,
  players TEXT[] NOT NULL
);
```

データベース起動

```bash
root# diesel migration run
```

サーバー起動

```bash
root# cargo run # local-container間の同期が早い場合
root# cargo run --target-dir /tmp/target # local-container間の同期が遅い場合
```

データ追加

- createRoom(ルーム作成)

```graphql
mutation {
  createRoom(name: "hoge", player: "fuga") {
    id, name, players
  }
}
```

- enterRoom(ルーム参加)

```graphql
mutation {
  enterRoom(player: "piyo", roomId: 1) {
    id, name, players
  }
}
```

データ取得

```graphql
query {
  rooms{id, name, players}
}
```

http://0.0.0.0:8080 にサーバーが建てられる．

## データベースの変更と確認方法

`up.sql`を変更した場合，以下のコマンドでデータベースの更新を行う．

```bash
diesel database reset
```

上記の変更後，`schema.rs`の変更が自動で行われ，以下のコマンドでデータベースのスキーマを確認できる．

```bash
diesel print-schema
```