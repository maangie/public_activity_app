# public_activity_app

[public_activity](https://github.com/public-activity/public_activity) gem を試すための Rails アプリケーションです。
モデルの作成・更新・削除などの操作を「アクティビティ」として記録し、タイムラインのように表示することを目指しています。

## 動作環境

| 項目 | バージョン |
| --- | --- |
| Rails | 5.0.3 |
| データベース | SQLite3 (1.3 系) |
| アプリケーションサーバー | Puma (3.x) |
| Bundler | 1.15 系 |

Rails 5.0 系が動く Ruby (2.2.2 以上、2.4 系まで) を使ってください。

## セットアップ

```sh
git clone https://github.com/maangie/public_activity_app.git
cd public_activity_app
bin/setup
```

`bin/setup` は gem のインストール、データベースの作成、ログと一時ファイルの削除をまとめて行います。

## 起動

```sh
bin/rails server
```

ブラウザで <http://localhost:3000> を開きます。

## よく使うコマンド

| コマンド | 内容 |
| --- | --- |
| `bin/rails console` | Rails コンソールを起動する |
| `bin/rails db:migrate` | マイグレーションを実行する |
| `bin/rails db:seed` | 初期データを投入する |
| `bin/rails test` | テストを実行する |
