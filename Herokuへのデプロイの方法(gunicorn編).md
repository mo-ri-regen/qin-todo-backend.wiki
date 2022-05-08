# Heroku CLI のダウンロード

https://devcenter.heroku.com/ja/articles/getting-started-with-python#-2

インストールしたら、コマンドシェルで heroku​ コマンドを使用できます。

heroku login​ コマンドを使って Heroku CLI にログインできるかを確認します。

# アプリケーションを準備する
gunicornはインストールしておくこと。

使用する Python バージョンを指定する runtime.txt、および Python の依存関係マネージャである Pip が使用する requirements.txt​
及びHerokuのプラットフォーム上にあるWebアプリがどのようなコマンドで実行されるのかを記述するファイルであるProcfileを準備する。

- runtime.txtに書く 情報 

`python-3.9.12`

- requirements.txtに書く情報

開発の時にdockerとpoetryを使っている場合には

`docker-compose exec qin-todo poetry export -f requirements.txt -o requirements.txt`

のコマンドを使って、docker-composeで動いているpoetryからrequirements.txtを出力する。

- procfileに書く情報

`web: gunicorn -w 4 -k uvicorn.workers.UvicornWorker api.main:app --log-file -`

最後に--log-file - と記述すれば，HerokuのログでWSGIの挙動のログが出力される。(なくてもOK!!)

- postgresqlを使用する時の注意点

DBがpostgreになっているので、postgresqlに置き換えることが必要

[postgreをpostgresqlに置き換える時に参考にしたもの](https://stackoverflow.com/questions/62688256/sqlalchemy-exc-nosuchmoduleerror-cant-load-plugin-sqlalchemy-dialectspostgre)

# herokuで新しいアプリを作成する。
- Heroku Dashboardで新規アプリケーションを作成


- add-onsにpostgresqlを検索し選択


# heroku　CLIを使ってアップロード

1. heroku CLIで自分のアカウントにログイン

`$ heroku login`

2. アップロードしたいアプリがあるフォルダに移動

`$ cd my-project/`

3. gitを初期化

`$ git init`

4. 作成したappと繋げる

`$ heroku git:remote -a myapp`

myappのところは、自分で設定した新しいアプリの名前にする。

5. git addする

`$ git add .`

6. gitをcommitする

`$ git commit -am "make it better"`

7. gitをpushする

ローカルリポジトリの非main​ブランチ (以下の例だとtestbranch​) から Heroku にコードをデプロイするには、次の構文を使用して、リモートの main​ ブランチにプッシュされるようにします。

`$　git push heroku testbranch:main`

8. migrationをする。

`$ heroku run python -m api.migrate_db`
