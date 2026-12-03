# 応援ランキング・負荷テスト

Go / Gin、PostgreSQL、Redis（Render Key Value）を使った応援ランキング API と負荷テスト用ダッシュボードです。ローカルでは Docker Compose、外部公開では Render Blueprint を使って起動できます。

## Render で公開する

リポジトリ直下の `render.yaml` が Web Service、PostgreSQL、Key Value の設定をまとめて管理します。

1. この GitHub リポジトリを Render から見られるように接続します。
2. Render Dashboard で **New + → Blueprint** を選び、このリポジトリを指定します。
3. Blueprint の内容を確認して **Apply** を選びます。Render が Docker イメージをビルドし、Web Service とデータサービスを作成します。
4. Web Service の **Events** と **Logs** でデプロイ完了を確認します。
5. サービスの `https://<service-name>.onrender.com` URL を開き、ダッシュボードが表示されることを確認します。

Blueprint は `DATABASE_URL` と `REDIS_URL` をデータサービスの内部接続 URL から自動設定します。アプリは Render が指定する `PORT` で待ち受け、`/api/health` をヘルスチェックに使います。HTML は Go サーバーから配信するため、追加の Static Site は不要です。

### PostgreSQL の `localhost:5432` 接続エラー

ログに `dial tcp [::1]:5432: connect: connection refused` と表示された場合、アプリが Render の PostgreSQL URL を受け取れず、ローカル開発用の `localhost` に接続しています。

1. Render Dashboard の **Blueprints** で、このリポジトリの Blueprint を開き、**Sync**（または **Apply**）して `render.yaml` の最新設定を反映します。通常の Web Service として作成した場合は、Blueprint として接続するか、次の手順で環境変数を設定します。
2. Web Service の **Environment** に `DATABASE_URL` があることを確認します。値は PostgreSQL の **Internal Database URL** を使います。秘密情報を含む URL をログやリポジトリに貼らないでください。
3. `REDIS_URL` も設定されていることを確認し、**Save, rebuild, and deploy** を選びます。
4. デプロイログに PostgreSQL の接続待ちが出ず、`/api/health` が `{"status":"ok"...}` を返すことを確認します。

Render 上で `DATABASE_URL` が未設定の場合、アプリは localhost へ接続せず、設定方法を示して起動を停止します。Blueprint から作成したサービスなら `fromDatabase` の参照が自動設定されます。

初期設定は無料プランです。無料 Web Service は一定時間アクセスがないとスリープし、次のアクセス時に起動待ちが発生します。無料 PostgreSQL は作成から30日で期限切れとなり、無料 Key Value は再起動時にキャッシュ内容が消える場合があります。継続運用やデータ保持が必要な場合は、Render Dashboard または `render.yaml` で各サービスを有料プランに変更してください。プランの最新条件は [Render の無料プラン説明](https://render.com/docs/free) を確認してください。

### Render での更新

変更を GitHub の接続ブランチに push すると、Render が自動で再デプロイします。Blueprint のサービス構成を変更した場合は Render Dashboard の Blueprint から同期してください。

## ローカルで起動する

Docker Desktop を起動した状態で、リポジトリのルートから実行します。

```bash
docker compose up --build -d
```

| モード | ダッシュボード |
| --- | --- |
| optimized | http://localhost:8080/ |
| naive | http://localhost:8081/ |

停止する場合:

```bash
docker compose down
```

DB と Redis のデータも削除する場合:

```bash
docker compose down -v
```

## ページ

- `/` ダッシュボード、ランキング、負荷テスト、計測履歴
- `/talents` 応援対象一覧
- `/talent?id=talent_a` 対象の詳細と応援ボタン
- `/api-docs` API リファレンス

## API

| メソッド | パス | 内容 |
| --- | --- | --- |
| GET | `/api/health` | 稼働確認、実行モード、サーバー時刻 |
| GET | `/api/talents` | 対象一覧と応援数 |
| GET | `/api/talents/{target_id}` | 対象の詳細 |
| POST | `/cheer/{target_id}` | 対象に応援を1件追加 |
| GET | `/ranking` | 応援数ランキング |

有効な対象 ID は `talent_a`、`talent_b`、`talent_c` です。不明な ID は 404 を返します。

```bash
curl https://<service-name>.onrender.com/api/health
curl https://<service-name>.onrender.com/api/talents
curl -X POST https://<service-name>.onrender.com/cheer/talent_a
curl https://<service-name>.onrender.com/ranking
```

## Render の参考資料

- [Blueprints](https://render.com/docs/infrastructure-as-code)
- [Docker Web Services](https://render.com/docs/docker)
- [無料プランの制限](https://render.com/docs/free)
