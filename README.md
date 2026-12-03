# 応援ランキング・負荷テスト

Go / Gin、PostgreSQL、Redis を使った応援ランキング API と負荷テスト用ダッシュボードです。`optimized` と `naive` の2モードを別ポートで起動し、応援数の書き込みやランキング表示を比較できます。

## 起動

```bash
docker compose up --build -d
```

| モード | ダッシュボード |
| --- | --- |
| optimized | http://localhost:8080/ |
| naive | http://localhost:8081/ |

どちらのモードでも以下の画面を使えます。

- `/` ダッシュボード、ランキング表示、負荷テスト、測定履歴
- `/talents` 応援対象一覧
- `/talent?id=talent_a` 対象の詳細と応援ボタン
- `/api-docs` API リファレンス

## API

| メソッド | パス | 内容 |
| --- | --- | --- |
| GET | `/api/health` | 稼働状態、モード、サーバー時刻 |
| GET | `/api/talents` | 対象一覧と現在の応援数 |
| GET | `/api/talents/{target_id}` | 対象の詳細 |
| POST | `/cheer/{target_id}` | 対象に応援を1件追加 |
| GET | `/ranking` | 応援数ランキング |

有効な対象 ID は `talent_a`、`talent_b`、`talent_c` です。未知の ID は 404 を返します。応援の POST は成功時 202 を返します。

```bash
curl http://localhost:8080/api/health
curl http://localhost:8080/api/talents
curl -X POST http://localhost:8080/cheer/talent_a
curl http://localhost:8080/ranking
```

## 停止

```bash
docker compose down
```

データボリュームも削除する場合は `docker compose down -v` を使います。
