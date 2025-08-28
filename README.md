🚀 Astro + Laravel + MySQL + Nginx 環境構築手順メモ
0️⃣ 環境起動

まずはすべてのサービスを起動（ビルド込み）する：

docker compose up -d --build


--build を付けることで Dockerfile が更新されていても再ビルドされる

正常に起動しているか確認する：

docker compose ps

1️⃣ Laravel 側の準備
1-1. PHP コンテナに入る
docker compose exec php bash

1-2. Laravel インストール

backend ディレクトリにインストールする：

composer create-project laravel/laravel . --prefer-dist


（もし既に Laravel がある場合はスキップ）

1-3. .env の編集
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=app
DB_USERNAME=app
DB_PASSWORD=secret

1-4. Laravel 初期セットアップ
php artisan key:generate
php artisan migrate

2️⃣ Astro 側の準備
2-1. フロントエンドコンテナに入る
docker compose exec frontend sh

2-2. Astro プロジェクト初期化

（まだ frontend ディレクトリが空の場合のみ）

npm create astro@latest . -- --template minimal

2-3. 依存関係インストール
npm install

2-4. 開発サーバー起動（手動確認用）
npm run dev -- --host 0.0.0.0


ブラウザで確認 →
👉 http://localhost:4321

3️⃣ Nginx で統合

Nginx コンテナが起動済みならブラウザから確認できる：

👉 http://localhost:8080

/ → Astro のフロントエンド

/api や /backend → Laravel 側（nginx の設定による）

4️⃣ よく使う操作コマンド
コンテナの起動・停止
docker compose up -d
docker compose down

コンテナの再起動
docker compose restart

ログ確認
docker compose logs -f php
docker compose logs -f frontend
docker compose logs -f mysql
docker compose logs -f nginx

5️⃣ 注意点

MySQL 8.4 以降では default-authentication-plugin は不要

node_modules は volume マウント済み → 再ビルドしても依存関係が残る

frontend や backend の中身はホスト（Windows側）から編集 → 自動でコンテナに反映

Nginx 設定ファイル（docker/nginx/dev.conf）を調整することで、フロント/バックのルーティングを切り替え可能

👉 ここまで終われば、Laravel と Astro が連携したフルスタック環境が完成です。
あとはフロントエンドから Laravel API を叩けるようにする流れになります。
