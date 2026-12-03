#　公開先URL
https://access-practice-go-cheer-spike-benchmark.onrender.com

# 応援ランキング・負荷テスト

Go / Gin と PostgreSQL を使った応援ランキング API と負荷テスト用ダッシュボードです。Redis は任意のランキングキャッシュとして利用します。Redis が未設定または利用できない場合も、PostgreSQL だけで動作します。

## Render で公開する

リポジトリ直下の `render.yaml` は Web Service と PostgreSQL を作成します。Redis / Key Value は作成しません。

1. Render Dashboard で **New + → Blueprint** を選び、この GitHub リポジトリを指定します。
2. Blueprint の内容を確認して **Apply** を選びます。
3. Render が Docker イメージ、Web Service、PostgreSQL を作成するまで待ちます。
4. Web Service の **Events** と **Logs** でデプロイ完了を確認します。
5. `https://<service-name>.onrender.com` を開き、ダッシュボードを確認します。

Blueprint は PostgreSQL の内部接続 URL を `DATABASE_URL` に設定します。アプリは Render が指定する `PORT` で待ち受け、`/api/health` をヘルスチェックに使います。Redis を使いたい場合のみ、Web Service の Environment に `REDIS_URL`（または `REDIS_ADDR`）を設定してください。

### PostgreSQL の `localhost:5432` 接続エラー

ログに `dial tcp [::1]:5432: connect: connection refused` と表示された場合、アプリが PostgreSQL URL を受け取れず、ローカル開発用の `localhost` に接続しています。

1. Render Dashboard の **Blueprints** で、このリポジトリの Blueprint を開き、**Sync** して最新設定を反映します。通常の Web Service として作成した場合は、Blueprint として接続するか、次の手順で環境変数を設定します。
2. Web Service の **Environment** に `DATABASE_URL` があることを確認します。値は PostgreSQL の **Internal Database URL** を使います。URL をログやリポジトリに貼らないでください。
3. **Save, rebuild, and deploy** を選びます。

Render 上で `DATABASE_URL` が未設定の場合、アプリは localhost へ接続せず、設定方法を示して起動を停止します。Blueprint から作成した場合は `fromDatabase` の参照が自動設定されます。

無料 Web Service は一定時間アクセスがないとスリープし、次のアクセス時に起動待ちが発生します。無料 PostgreSQL は作成から30日で期限切れになります。継続運用やデータ保持が必要な場合は有料プランを選んでください。最新条件は [Render の無料プラン説明](https://render.com/docs/free) を確認してください。

変更を GitHub の接続ブランチに push すると Render が再デプロイします。Blueprint のサービス構成を変更した場合は、Dashboard から Blueprint を同期してください。

## ローカルで起動する

Docker Desktop を起動し、リポジトリのルートで実行します。

```bash
docker compose up --build -d
```

| モード | ダッシュボード |
| --- | --- |
| optimized | http://localhost:8080/ |
| naive | http://localhost:8081/ |

停止:

```bash
docker compose down
```

DB / Redis のデータも削除:

```bash
docker compose down -v
```

## ページ

- `/` ダッシュボード、ランキング、負荷テスト、計測履歴
- `/talents` 応援対象一覧
- `/talent?id=talent_a` 対象詳細と応援ボタン
- `/api-docs` API リファレンス

## API

| メソッド | パス | 内容 |
| --- | --- | --- |
| GET | `/api/health` | 稼働確認、モード、サーバー時刻 |
| GET | `/api/talents` | 対象一覧と応援数 |
| GET | `/api/talents/{target_id}` | 対象詳細 |
| POST | `/cheer/{target_id}` | 応援を1件追加 |
| GET | `/ranking` | 応援数ランキング |

有効な対象 ID は `talent_a`、`talent_b`、`talent_c` です。不明な ID は 404 を返します。

```bash
curl https://<service-name>.onrender.com/api/health
curl https://<service-name>.onrender.com/api/talents
curl -X POST https://<service-name>.onrender.com/cheer/talent_a
curl https://<service-name>.onrender.com/ranking
```
