# Ore's-CADw

線・四角・丸をざっくり描くと自動で整う、ブラウザで使う2D作図ツールです。寸法を数字で直すと図形がついてきます。現場で「こんな感じ」を見せるのにちょうどいい道具です。

- 使う: https://orescad.endowz1975.workers.dev/
- インストール不要。PC・タブレットのブラウザで動き、ホーム画面に追加すればオフラインでも使えます。

![Ore's-CADw の画面](https://oreslab.endowz1975.workers.dev/img/orescad.png)

## できること

- **フリーハンドの自動補正**、駆動寸法、穴（タップ・ザグリ）
- **画層・ブロック**、ミラー・配列・面取り・塗りつぶし
- **DXF の読み込み／書き出し**、PDF・PNG、図枠と表題欄
- **図面ファイルは `.cdnyar`**：寸法のつながりやブロックも全部残ります。インストールすれば、PC ではダブルクリックで開けます（以前の `.ncad.json` も開けます）。

## ファイル（.cdnyar）

俺のアプリ（Ore-Apps）共通の保存形式です。中身は ZIP で、どのアプリのデータかを示す札（`mimetype`）と、図面のデータ（`manifest.json`）が入っています。ほかのアプリのファイルを開こうとすると「○○用のデータです」と表示して、そのアプリへの案内を出します。読み書きの部品は `app/nyar.js` で、どのアプリも同じものを使っています。ほかの CAD とのやり取りは、これまでどおり DXF です。

## 作り方（開発者向け）

- ビルドは不要です。アプリ本体は `app/index.html`、ファイルの読み書きは `app/nyar.js`（全アプリ共通）。
- 手元で確認: `py -m http.server 8080 --directory app` → http://localhost:8080/
- 公開（Cloudflare）: `npx wrangler deploy`（`app/` を配信）
- 中身を変えたら、`app/sw.js` の `VERSION` を上げてください（オフライン用の保存が入れ替わります）。

## ライセンス・クレジット

- コード: MIT License（`LICENSE`）
- 猫の画像（`assets/`）: 転用・再配布はご遠慮ください。
- PDF の書き出しには [jsPDF](https://github.com/parallax/jsPDF)（MIT）を、使うときにネットから読み込んでいます。
- プログラムを書くのは、Anthropic 社の Claude 君に丸ごとぶん投げました。
