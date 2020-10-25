Welcome to the card-playroom-server wiki!

actix-webの[サンプルコード](https://github.com/actix/examples)

## セットアップ手順

PostgreSQLを起動し，ユーザpostgresに移動

```bash
root# service postgresql start
root# su - postgres
```

PostgreSQLを実行し，デフォルト役割`postgres`のパスワードを変更する．
rootに戻る．

```bash
postgres$ psql
psql (11.9 (Debian 11.9-0+deb10u1))
Type "help" for help.

postgres=# \password postgres
Enter new password: 
Enter it again:
postgres=# \q
postgres$ exit
root# 
```

その後，`/etc/postgresql/11/main/pg_hba.conf`の最初の行の一番右側を`peer`から`md5`に変更．

```conf
local   all             postgres                                md5 # <- peer
```

PostgreSQLを再起動

```bash
root# service postgresql stop
root# service postgresql start
```

```bash
root# createdb -U postgres -O postgres mydb
root# psql "postgres://postgres:postgres@localhost/mydb"
```

`.env`ファイルに`DATABASE_URL=postgres://postgres:postgres@localhost/mydb`を追加．

`diesel`のセットアップを行う．

```bash
root# diesel setup
root# diesel migration generate create_rooms
```

`up.sql`に以下を追記．

```sql
CREATE TABLE rooms (
  id   SERIAL  PRIMARY KEY,
  name VARCHAR NOT NULL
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

データ追加(createRoom)

```graphql
mutation {
  createRoom(name: "hoge") {
    id, name
  }
}
```

データ取得

```graphql
query {
  rooms{id, name}
}
```