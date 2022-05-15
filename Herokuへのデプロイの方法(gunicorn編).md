# Herokuにアカウントを作成と Heroku CLI のダウンロード

- アカウント作成

https://id.heroku.com/login

- Heroku CLIのダウンロード

https://devcenter.heroku.com/ja/articles/getting-started-with-python#-2

インストールしたら、コマンドシェルで heroku​ コマンドを使用できます。

heroku login​ コマンドを使って Heroku CLI にログインできるかを確認します。

# アプリケーションを準備する
gunicornがインストールされていない場合にはインストールしておくこと。

`docker-compose run --entrypoint "poetry add gunicorn" qin-todo`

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

<img width="558" alt="スクリーンショット 2022-05-08 11 01 07" src="https://user-images.githubusercontent.com/35921987/167278700-13f43a31-5dfa-49ef-86f7-537dc496efc9.png">

- add-onsにpostgresqlを検索し選択

<img width="922" alt="スクリーンショット 2022-05-08 11 02 40" src="https://user-images.githubusercontent.com/35921987/167278701-27933dce-3454-4231-b12e-f114f260ec67.png">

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

`$　git push heroku testbranch:main -f` 

-fは、強制的にpushする時に用いる。

8. migrationをする。

`$ heroku run python -m api.migrate_db`
