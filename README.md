# Ore's-CADw

線・四角・丸をざっくり描くと自動で整う、ブラウザで使う2D作図ツールです。寸法を数字で直すと図形がついてきます。現場で「こんな感じ」を見せるのにちょうどいい道具です。

- 使う: https://orescad.endowz1975.workers.dev/
- インストール不要。PC・タブレットのブラウザで動き、ホーム画面に追加すればオフラインでも使えます。

![Ore's-CADw の画面](https://oreslab.endowz1975.workers.dev/img/orescad.png)

## できること

- **フリーハンドの自動補正**、駆動寸法、穴（タップ・ザグリ）
- **画層・ブロック**、ミラー・配列・面取り・塗りつぶし
- **DXF の読み込み／書き出し**、PDF・PNG、図枠と表題欄

## 作り方（開発者向け）

- ビルドは不要です。アプリ本体は `app/index.html` の1ファイル。
- 手元で確認: `py -m http.server 8080 --directory app` → http://localhost:8080/
- 公開（Cloudflare）: `npx wrangler deploy`（`app/` を配信）
- 中身を変えたら、`app/sw.js` の `VERSION` を上げてください（オフライン用の保存が入れ替わります）。

## ライセンス・クレジット

- コード: MIT License（`LICENSE`）
- 猫の画像（`assets/`）: 転用・再配布はご遠慮ください。
- PDF の書き出しには [jsPDF](https://github.com/parallax/jsPDF)（MIT）を、使うときにネットから読み込んでいます。
- プログラムを書くのは、Anthropic 社の Claude 君に丸ごとぶん投げました。
