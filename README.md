# お忘れ物ゼロ / Owasuremono Zero

降りる3分前に、持ち物を思い出す。
Remember your things 3 minutes before your stop.

乗った列車の位置と遅れから、AIが到着時刻を予測し、スマホとスマートウォッチに知らせるアプリのモック（デモ）です。
A mock (demo) of an app where AI predicts your arrival from your train's position and delays, and alerts your phone and smartwatch.

## デモ / Demo

- GitHub Pages: `https://github.com/msprimary9431-dotcom.github.io/owasuremono-zero/`
- `index.html` をブラウザで開くだけでも動きます。/ You can also just open `index.html` in a browser.

### 操作 / How to use

1. 保存した経路「西船橋 → 中野」を選ぶ / Pick the saved route
2. ホームで乗る列車を選ぶ / Pick your train on the platform
3. 「再生」で時間を進める（1秒＝1分）/ Press Play (1 second = 1 minute)
4. 「遅れを発生させる」「地下でデータ欠落」で、AIの予測が変わる様子を確認 / Try “cause a delay” and “data loss underground” to see the AI prediction change

## 使う技術 / Technologies

| 技術 / Technology | 役割 / Role |
|---|---|
| ODPT（公共交通オープンデータセンター） | 時刻表・運行情報・列車の位置を共通の形式で取得 / Timetables, service status and train locations |
| GPS | 地上区間で列車の位置を確認 / Position on above-ground sections |
| Nebius Token Factory | GPSが届かない地下や遅延時に、推論モデルが位置と到着時刻を推定 / When GPS drops, an inference model estimates position and arrival |

## このデモについて / About this demo

- 運行情報・時刻・列車番号は、すべてデモ用のサンプルです。実際の運行状況ではありません。
  All service information, times and train numbers are sample data, not real service status.
- ODPTは利用申請をしていません。運行情報と列車の位置は、各鉄道会社のホームページの遅延情報で代替する前提です。
  We have not applied for ODPT; this prototype assumes delay notices on railway websites instead.
- AI（Nebius）の予測は画面上の再現で、実際にはAPIを呼び出していません。本番ではサーバー側からOpenAI互換API（`https://api.tokenfactory.nebius.com/v1/`）を呼び出し、APIキーはアプリに置きません。
  The Nebius AI prediction is simulated on screen and does not call the API. In production, the server calls the OpenAI-compatible API and API keys are never stored in the app.

## ファイル / Files

- `index.html` … モック本体（HTML・CSS・JavaScriptを1ファイルに収録）/ The whole mock in one file
