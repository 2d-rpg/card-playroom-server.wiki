Welcome to the card-playroom-server wiki!

actix-webの[サンプルコード](https://github.com/actix/examples)

PostgreSQLを起動し，ユーザpostgresに移動

```bash
root# service postgresql start
root# su - postgres
```

PostgreSQLを実行し，デフォルト役割`postgres`のパスワードを変更する．

その後，`/etc/postgresql/11/main/pg_hba.conf`の最初の行の一番右側を`peer`から`md5`に変更．

```bash
postgres$ createuser noda
postgres$ psql
psql (11.9 (Debian 11.9-0+deb10u1))
Type "help" for help.

postgres=# \password postgres
Enter new password: 
Enter it again:
```