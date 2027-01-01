# らくらくクイズメーカー

オリジナルのクイズを簡単にまとめて作成・出題できる静的 Web アプリです。

- 公開サイト: https://kogarashi61.github.io/quiz-maker/

## 主な機能

- クイズリストの作成・編集・複製・並び替え・削除
- 問題と解答の一括入力・個別編集（区切り文字のカスタマイズ対応）
- 全問 / 間違えた問題のみの出題、順番 / ランダム出題
- ブラウザ（`localStorage`）への自動保存と、アカウント登録によるクラウド同期（Firebase）
- ホーム画面追加（PWA）対応

## ファイル構成

ビルド不要の静的サイト構成で、そのまま GitHub Pages で公開できます。

- `index.html` — 画面マークアップおよび Firebase 認証・同期スクリプト
- `style.css` — スタイルシート
- `script.js` — クイズの作成・編集・出題ロジック
- `manifest.json` / `quiz-maker*.png` — PWA 設定およびアイコン画像

## ローカル開発

Node.js がインストールされた環境で、以下のコマンドを実行します。

```bash
# 初回のみ開発用ツールをインストール
npm install

# ローカル確認サーバーを起動（http://localhost:8080）
npm run dev
```

### コードチェック・整形

```bash
# ESLint による JS チェック
npm run lint

# Prettier によるフォーマット確認
npm run format:check

# Prettier による自動整形
npm run format
```
