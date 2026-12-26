# Zeroichiba-Workshop

ぜろくんの VRChat向けアセットの配布ファイルと、その配布ページです。ページは <https://superzero1288.github.io/Zeroichiba-Workshop/> で公開します。

| 場所 | 中身 |
|---|---|
| `Avatar.cat/`・`World.cat/` | 配布ファイル。名前が `.cat` で終わるフォルダがカテゴリ、`.ast` で終わるフォルダがアセットです |
| `docs/` | 配布ページ（`index.html`・`catalog.css`・`catalog.js`・`404.html`）、軽いプレビュー画像（`previews/`）、画像を作るスクリプト（`scripts/`）、テスト（`tests/`） |

## アセットを増やす

カテゴリの中に `名前.ast` のフォルダを作り、次の3つを入れます。`main` に入れると、配布ページにそのまま並びます（ページの編集は不要です）。

- `info.txt`：説明と導入条件
- `Picture1.png` などの画像
- `Distribution/`：配布ファイル

## ページの公開のしくみ

- Settings → Pages で `main` の `/docs` を選んで公開します。リポジトリの名前がそのままアドレスになります。
- 色・文字・ツールバー・検索などの共通デザイン（`/site/`）とアイコン（`/favicon.ico` など）は、本体の [superzero1288.github.io](https://github.com/SuperZero1288/superzero1288.github.io) にあるものをそのまま読み込みます。ガジェット向け（`/g/`）から来たときの見た目も、本体の `site/gadget-pages.css` にまとめてあります。
- 本体で `/site/` のファイルを変えて `?v=` の番号を上げたときは、`docs/index.html` と `docs/404.html` の番号も同じにします。
- 前の `/vrchat-assets/` を開いた人は、本体のリポジトリにある転送ページからここへ移ります。

## 手元での確認とテスト

`docs/` の中で実行します。`npm run site` が、本体のサイトを `.site/` に取ってきて、その中の `/Zeroichiba-Workshop/` を `docs/` につなぎます。

```sh
cd docs
npm ci
npx playwright install chromium
npm run site
python3 -m http.server 8000 --directory .site   # http://127.0.0.1:8000/Zeroichiba-Workshop/
```

テストは `npm test`（本体の最新版を取り直してから実行します）。`docs/` を変えたとき・PR・毎週月曜の朝に、GitHub Actions でも同じテストが動きます。

## 配布ページのしくみ

ページは、このリポジトリの公開ツリーを読み込み（`docs/catalog.js`）、`.cat` をカテゴリ、`.ast` をアセットとして表示します。`info.txt` が説明と導入条件、`Distribution/` 内のファイルが配布ファイルです。配布物はページ側へコピーせず、GitHub上の原本へリンクします。

- `?category=…` / `?asset=…` でカテゴリ・アセットへの直接リンクが可能
- ブラウザの戻る／進むに対応し、一覧へ戻ると選択していたカードにフォーカスを復帰
- GitHub APIに接続できないときは、取得済みのツリーを利用できる場合に限り前回のカタログを表示（画像・説明・ダウンロードまでオフライン対応するものではありません）
- 説明の読み込みに失敗しても配布ファイルへのリンクは維持
- 前のデザインの配布ページは、本体のリポジトリの `legacy/vrchat-assets/` にあります。同じ仕組みの写しで、プレビュー画像は`docs/previews/` を使います

## 軽量プレビューの更新

GitHubの原画像から、一覧用640px・詳細用1440pxのWebPを生成します。画像のGit blob SHAと一致するプレビューだけを使用し、原画像が更新された場合やプレビューがない場合は原画像へフォールバックします。原画像を開くリンクは維持しています。

```sh
cd docs
python3 -m venv .venv
.venv/bin/pip install -r scripts/preview-requirements.txt
.venv/bin/python scripts/sync-catalog-previews.py
```

生成される `docs/previews/manifest.json` とWebPを確認して、Gitへ追加してください。同じSHAの画像は再生成しません。アセットの原本は変更しません。初回の3画像は、原PNG合計約27.5MBに対し、大小6枚のWebP合計約246KBになっています。

アセットの構成や原画像を変えたときは、テスト用データも更新します。

```sh
gh api 'repos/SuperZero1288/Zeroichiba-Workshop/git/trees/main?recursive=1' > docs/tests/fixtures/catalog-tree.json
```
