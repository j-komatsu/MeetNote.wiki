# MeetNote 環境構築資料（フロントエンド）

## 必要なツールとバージョン

1. **Node.js と npm**
   - Node.js バージョン: 18.x
   - npm バージョン: 9.x（Node.jsに同梱）
   - ダウンロードリンク: [[Node.js公式サイト](https://nodejs.org/)](https://nodejs.org/)

2. **Vue CLI**
   - バージョン: 5.0.8
   - インストールコマンド: 
     ```bash
     npm install -g @vue/cli
     ```

---

## 環境構築手順

### 1. Node.js のインストール
1. [[Node.js公式サイト](https://nodejs.org/)](https://nodejs.org/)からLTSバージョンをダウンロードし、インストール。
2. コマンドラインで以下を実行し、バージョンを確認:
   ```bash
   node -v
   npm -v
   ```

### 2. Vue CLI のインストール
1. 以下のコマンドを実行してVue CLIをグローバルインストール:
   ```bash
   npm install -g @vue/cli
   ```
2. インストール完了後、バージョンを確認:
   ```bash
   vue --version
   ```

### 3. プロジェクトのセットアップ
1. プロジェクトフォルダを作成:
   ```bash
   mkdir frontend
   cd frontend
   ```
2. Vueプロジェクトを作成:
   ```bash
   vue create .
   ```
   - **Preset選択**: `Default ([Vue 3] babel, eslint)` を選択。

### 4. 開発サーバーの起動
1. 以下のコマンドで開発サーバーを起動:
   ```bash
   npm run serve
   ```
2. ブラウザで `http://localhost:3001` にアクセスし、アプリケーションが動作することを確認。

---

## ディレクトリ構成
```
/frontend
  /src
    /components    # 再利用可能なコンポーネント
    /router        # ルーティング設定
    /store         # 状態管理（必要な場合）
    /assets        # 画像やCSSファイル
```

---

## 主なコマンド

### 1. 依存関係のインストール
```bash
npm install
```

### 2. 開発サーバーの起動
```bash
npm run serve
```

### 3. 本番用ビルド
```bash
npm run build
```

### 4. Lintエラーの修正
```bash
npm run lint
```

---

## 注意事項
- **ポート番号**: デフォルトで3001を使用。他のアプリケーションと競合する場合は `vue.config.js` で変更可能。
- **依存関係**: インストールエラーが発生した場合は、`package-lock.json` を削除し、再度 `npm install` を実行。
- **CORS対策**: バックエンドとの通信時にCORSエラーが発生する場合は、バックエンドで適切なCORS設定を行う。