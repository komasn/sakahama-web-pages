# 坂浜市役所住民課、幽霊の転入届を承ります（Web版公開リポジトリ）

ビジュアルノベルゲーム **『坂浜市役所住民課、幽霊の転入届を承ります』**（v1.0）の Ren'Py Web ビルド成果物を GitHub Pages で公開するためのリポジトリです。

ブラウザから直接プレイできます。

- **公開URL（GitHub Pages）**: https://komasn.github.io/sakahama-web-pages/

## 作品概要

坂浜市役所住民課で働く元SEの職員・新田が、深夜の庁舎で独力開発中の「手続き案内シミュレーター」に向き合っていたことから物語が動き出すビジュアルノベル作品です。

- **タイトル**: 坂浜市役所住民課、幽霊の転入届を承ります
- **バージョン**: 1.0
- **ジャンル**: ビジュアルノベル
- **対応環境**: Web ブラウザ（PC / スマートフォン対応・PWA 対応）

> ※ 本作品はフィクションです。

## プレイ上のヒント（Web版機能）

- 画面左上のメニューボタン（`≡`）から、ブラウザに保存されたセーブデータの **Export Saves（書き出し）** / **Import Saves（読み込み）** および **Download Log（ログ取得）** が行えます。
- PWA（Progressive Web App）に対応しており、対応ブラウザからホーム画面に追加して起動できます。
- 音源は MP3 形式に統一しており、iOS Safari 等の環境でも再生しやすい構成になっています。

## リポジトリ構成

このリポジトリには、Ren'Py（8.6.2）でビルドされた静的 Web アセット一式を配置しています。

```text
.
├── index.html             # Web版エントリポイント（キャンバス・UI・スプラッシュ）
├── game.zip               # スクリプト・GUI・フォント・効果音等を含むコアパッケージ
├── game/
│   ├── images/            # プログレッシブダウンロード用の背景・立ち絵・小物画像（WebP）
│   └── audio/             # プログレッシブダウンロード用のBGM（MP3）
├── renpy.wasm             # Ren'Py WebAssembly ランタイム
├── renpy.js               # Ren'Py ランタイムローダー
├── renpy-pre.js           # 起動前初期化・セーブ入出力処理
├── renpy.data             # ランタイム用データファイル
├── index.html.symbols     # デバッグシンボル
├── web-presplash.jpg      # ロード中に表示されるスプラッシュ画像
├── manifest.json          # PWA マニフェスト
├── service-worker.js      # PWA Service Worker
├── pwa_catalog.json       # キャッシュ対象アセット一覧
├── icons/                 # PWA / ファビコン用アイコン群
└── .nojekyll              # GitHub Pages の Jekyll 処理無効化ファイル
```

## ローカルでの動作確認

WebAssembly や Service Worker、プログレッシブダウンロードを利用しているため、`index.html` を直接開くのではなくローカルの HTTP サーバー経由でアクセスしてください。

```bash
python3 -m http.server 8000
```

起動後、ブラウザで `http://localhost:8000/` を開きます。

## クレジット・使用技術

- **原作**: こまごろ
- **企画・スクリプト構成**: Welcom-SakaHama-CityOffice Project
- **ビジュアルアセット**: `renpy_assets` 共有アセットライブラリ（`anime_warm_lineart_v1`）
- **サウンド・BGM**: Procedural Ambient Audio
- **使用フォント**: Noto Sans CJK JP（SIL Open Font License 1.1）
- **使用エンジン**: [Ren'Py](https://www.renpy.org/)（8.6.2 / RenPyWeb）
