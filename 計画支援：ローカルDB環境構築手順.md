# 本ドキュメントの目的
計画支援の画面を動かすために必要なDB環境の構築を説明するためのページです。

🖼画面イメージ<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/f1acb0d2-deeb-4621-aab2-3ab6a0243ced" />

# 前提

## 1. dumpデータ取得
共有ドライブよりdumpデータを取得し、解凍データを`db` ディレクトリに配置します。
https://drive.google.com/file/d/15v6W0f7ocsuRUbMi9kBv1y6j7_aYc3If/view?usp=drive_link

## 2. Dockerコンテナ起動
`tools` ディレクトリに移動し、Dockerコンテナを起動します。

```bash
cd tools
docker compose -f ./docker/compose.yaml up -d
````

## 3. データインポート

MySQLコンテナに対し、dumpデータ（`teiho_dump.sql`）をリストアします。
※コマンドは `tools` ディレクトリ直下で実行することを想定しています。

```bash
docker exec -i teiho-mysql mysql -uroot -proot teiho < db/teiho_dumpdata.sql
```
