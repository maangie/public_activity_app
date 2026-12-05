# public_activity_app

[public_activity](https://github.com/public-activity/public_activity) gem を試すための Rails アプリケーションです。
モデルの作成・更新・削除などの操作を「アクティビティ」として記録し、タイムラインのように表示することを目指しています。

## 動作環境

| 項目 | バージョン |
| --- | --- |
| Ruby | 4.0.10 (`.ruby-version` で指定) |
| Rails | 8.1.4.1 |
| データベース | SQLite3 (sqlite3 gem 2.x) |
| アプリケーションサーバー | Puma |
| アセット | Propshaft、importmap-rails、Turbo、Stimulus |

## セットアップ

```sh
git clone https://github.com/maangie/public_activity_app.git
cd public_activity_app
bin/setup
```

`bin/setup` は gem のインストール、データベースの準備、ログと一時ファイルの削除をまとめて行い、最後に開発サーバーを起動します。
サーバーを起動したくないときは `bin/setup --skip-server` とします。

## 起動

```sh
bin/dev
```

ブラウザで <http://localhost:3000> を開きます。

## よく使うコマンド

| コマンド | 内容 |
| --- | --- |
| `bin/rails console` | Rails コンソールを起動する |
| `bin/rails db:migrate` | マイグレーションを実行する |
| `bin/rails db:seed` | 初期データを投入する |
| `bin/rails test` | テストを実行する |
| `bin/rubocop` | RuboCop でコードスタイルを検査する |
| `bin/brakeman` | Brakeman でセキュリティを検査する |
| `bin/ci` | CI と同じ検査をまとめて実行する |
