# database-app-practice

## 概要

COACHTECH 教材 Tutorial 9-3「データベース操作ハンズオン演習」で作成した成果物です。
Laravelのマイグレーション、シーダー、クエリビルダを利用して商品管理システムを作成しました。

## 使用技術

- PHP 8.x
- Laravel 10.x
- MySQL
- マイグレーション、シーダー

## 学んだこと

- マイグレーションによるテーブル作成
- シーダーによるテストデータ作成
- クエリビルダによるデータ取得

## 動作確認

1. Dockerコンテナを起動 vendor/bin/sail up -d
2. マイグレーションを実行 vendor/bin/sail artisan migrate
3. シーダーを実行 vendor/bin/sail artisan db:seed --class=ProductSeeder
4. http://localhost/products へアクセス
5. シーダーで設定したテストデータが表示される
