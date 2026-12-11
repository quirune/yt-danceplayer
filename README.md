# YouTube Dance Practice Player

YouTube IFrame Player API を使った、振り練習用の Web プレーヤーです。動画をダウンロードせず、URL を入力して再生します。

[アプリを開く](https://quirune.github.io/yt-danceplayer/)

## できること

- YouTubeのURLまたは動画IDを入力して埋め込み再生
- 左右反転、拡大、表示位置の調整
- 再生速度の変更とシーク
- URLや表示設定のlocalStorage保存

## 開発のねらいと構成

振り付けを確認するときの「反転して見たい」「細かい動きを拡大したい」という操作をまとめたReact・TypeScript・Vite製のツールです。YouTube IFrame Playerとの通信と、タッチ・マウス操作の状態管理を実装しています。

再生可否・速度・画質などはYouTubeと対象動画の制約に依存します。動画のダウンロード機能はありません。動画の権利は各権利者に帰属します。

## ローカル起動

```bash
npm install
npm run dev
```

ブラウザで `http://localhost:3001/` を開きます。

## ビルド確認

```bash
npm run build
```

## GitHub Pages

Settings → Pages → Source で GitHub Actions を選択すると、main への更新時に自動ビルド・公開されます。YouTube動画の再生にはインターネット接続が必要です。旧サイトのlocalStorageに保存された設定は新しいドメインには引き継がれません。
