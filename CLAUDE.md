# CLAUDE.md

このファイルは、このリポジトリで作業する Claude Code (claude.ai/code) への手引きです。

## 概要

`claude/` 配下の各プロジェクトのうちゲーム系を除いたものを紹介する、静的な一覧+詳細ページ構成のポートフォリオサイト。ビルド不要、ライブラリ依存なし(見出し用Webフォント「Zen Kaku Gothic New」のみGoogle Fontsから読み込み、読めない環境ではシステムフォントで表示される)。

## 開発

`index.html` を直接開くか、ディレクトリを静的配信する(例: `python -m http.server`)。ビルド/lint/テストのコマンドは無い。

## アーキテクチャ

- **`data.js`**: 掲載する全プロジェクトのデータ(`PROJECTS` 配列)を一元管理する唯一のソース。`index.html`(一覧)と `project.html`(詳細)の両方が `<script src="data.js">` で読み込む。新規プロジェクト追加時はこの配列に1件追記するだけでよい。詳細なフィールド仕様は `README.md` を参照。
- **`style.css`**: デザイントークン(`:root` の CSS変数)と、一覧ページ・詳細ページ共通のコンポーネントスタイルを1ファイルに集約。`index.html`/`project.html` はどちらもこれを `<link rel="stylesheet">` で読み込むのみで、スタイルの重複は無い。
- **`index.html`**: カテゴリタブによる絞り込み(`renderFilters`/`render`)をバニラJSで実装。各カードのタイトル・「詳細を見る」リンクは `project.html?id=<id>` を指す。
- **`project.html`**: 詳細ページの共通テンプレート。URLの `?id=` クエリパラメータで `PROJECTS` 配列から該当データを検索して描画する(`getProject`/`renderProject`)。該当IDが無い場合は `renderNotFound()` で簡易的な404相当の表示を出す。プロジェクトごとに個別ファイルは作らない。
- `demo` フィールドは、このリポジトリの `demos/` 配下に実体があり相対パスで動く静的Webアプリ(旅費精算アプリ・傘予報)か、外部にデプロイして動作確認済みの公開URL(習慣トラッカー: Render)にのみ設定する。GAS製システムは単体では起動できないため設定しない。LP制作の見本(飲食店「くゆり」`demos/kuyuri/`、工務店「あかね工務店」`demos/akane-koumuten/`、パン屋「麦と灯」`demos/mugitohi/`、旅館「しずく庵」`demos/shizukuan/`、美容室「そらのね」`demos/soranone/`、接骨院「つむぎ接骨院」`demos/tsumugi/`)は架空の店舗・会社のデモで、このリポジトリ内が実体(元プロジェクトのコピーではない)。くゆりの写真は生成AIのイメージ、ほかの5本のイラストはすべてコード描画で、どれも架空である旨をページ上に明記している。外部URLを設定する場合は、リンク切れを掲載しないよう実際にアクセスできることを確認してからにすること。`demos/` の中身は元プロジェクト(`../travel-expense-splitter/`, `../umbrella-forecast/`)からのコピーであり、このリポジトリが公開用の単独リポジトリ(GitHub: alicia0901/portfolio, GitHub Pagesで公開)であるため同梱している。元プロジェクト側を更新した場合はこちらにも反映すること。
- `impact`(導入前後の比較)は `before → after` の数値で表示する。現状すべてのプロジェクトが `basis: "estimate"`(推測値)であり、実際に計測した数値ではない。数字を大きく見せるぶん、`basis !== "measured"` の比較には数字のすぐ上に「目安」ラベル(`.m-est`)を付け、一覧のWorks見出し下の注記文(index.htmlの`.works-note`)と詳細ページの比較セクションの一文(project.htmlの`.disclaimer`)でも注記している。実測・検証したデータがある場合のみ `basis: "measured"` にし、これらの注記を出さない。一覧カードには `headlineMetric()` で選んだ比較を1つだけ出し、全件は詳細ページに出す。推測値を実測であるかのように表示しないこと。
- `screenshot` フィールド(任意)は `assets/screenshots/` の画像を一覧カード上部(16:9・上端基準で切り抜き)、ヒーローの重ね表示(`renderHeroMedia`)、詳細ページの「画面」セクションに出す。一覧の並びは `arrange()` が決め、スクショありと無しのカードを左右交互に組み合わせる。カードでは縮小されるので、文字が読めるよう狭めのビューポート・高解像度(deviceScaleFactor 2〜3)で撮る。現状は旅費精算・習慣トラッカー・LP制作の見本6本(GitHub Pages上の公開ページを実際に開いて撮影。新しい5本は 1100×620・deviceScaleFactor 2)のみ。傘予報は撮影環境から天気APIに接続できず、APIレスポンスを差し替えた画像は捏造にあたるため未掲載。GAS製システムはGoogle上でしか動かず、実店舗の予約データが写らないテスト環境が必要なため未掲載。
- サイト全体は常時ダーク基調の固定デザインで、ライトテーマは無い(`prefers-color-scheme` には追従しない)。動きは `prefers-reduced-motion` の設定で止まる。
- **`card.html`**: 電子名刺ページ。`index.html` の上部ナビと Contact セクションからリンクされている。`assets/card-qr.png`(card.html自身のURLを指すQRコード)は外部APIで一度だけ生成して同梱した静的画像で、ページ表示時に外部通信は発生しない。`assets/alicia0901.vcf` は「連絡先を保存」ボタンからダウンロードされるvCard。名前・肩書き・URLを変更する場合は `card.html` の表示・vCard・QR画像の3箇所を揃えて更新すること(QR画像の作り直し方は README.md 参照)。
  - このページはグロー背景・グラデーション・グラスモーフィズムを使った独自の固定デザインにしている。トークンはグローバルの `:root` を上書きせず `style.css` の `.card-page{ --cp-*: ... }` にスコープしたローカル変数として定義しているので、他ページのテーマには影響しない。
  - 「名刺を共有する」ボタン(`#shareBtn`)は `navigator.share()`(対応環境ではOSの共有シートを開く)を優先し、非対応環境では `navigator.clipboard.writeText()` でリンクをコピーする。どちらも使えない最終フォールバックとしてのみ `window.prompt()` を使う(通常のブラウザではまず到達しない経路)。共有対象のURL・タイトル・本文はスクリプト内で直書きしているので、`card.html` の名前やURLを変更した場合はここも合わせて更新すること。

## 更新時の注意

メールアドレスは公開しない。問い合わせは Googleフォーム(https://forms.gle/qShdYimC3fpRYBqr5、作成者のGoogleアカウントで管理・回答はメール通知)に集約しており、`index.html` の Contact・`card.html`・`assets/alicia0901.vcf` のどこにも mailto リンクやアドレスを載せないこと。

このページが紹介する対象は `claude/` ワークスペースの直下フォルダ一覧に依存する。新しい非ゲーム系プロジェクトが追加された場合は `data.js` への追記を検討し、ゲーム系プロジェクトは掲載しない。スクリーンショットや画像を追加する場合、実際に動作させて撮影したもの以外(生成・捏造した画像)は掲載しないこと。
