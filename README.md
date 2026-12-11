# D-Player

**A YouTube-based video player for dance and choreography practice.**

[Open app](https://quirune.github.io/yt-danceplayer/) · [日本語](#日本語)

## Overview

D-Player brings mirroring, magnification and playback controls together in a web player designed for practicing choreography. Videos are played using YouTube embeds rather than downloaded.

## Motivation

I wanted a simpler way to practice dance choreography without having to screen-record YouTube videos just to mirror them or adjust how they are displayed. D-Player brings these practice controls directly into a browser-based player.

## Features

- Load a YouTube URL or video ID.
- Horizontally mirror the video.
- Zoom up to 5× and pan to focus on specific movements.
- Playback speed options from 0.25× to 2×, subject to YouTube support.
- Seek bar and short forward/backward jumps.
- Touch and mouse controls; tap or click to toggle the interface.
- Local persistence of video and display preferences.
- Home-screen installation metadata for supported browsers.

## Usage

Open the app, enter a YouTube URL or video ID, and load the video. Use the mirror, speed and seek controls to practice; pinch to zoom on touch devices and drag to pan when zoomed in.

## Implementation

React, TypeScript, Vite, CSS and Lucide icons. The embedded player communicates through messages, with playback information used to synchronize the custom controls. Gesture state and display transformations are managed separately from playback state.

## Development

```bash
git clone https://github.com/quirune/yt-danceplayer.git
cd yt-danceplayer
npm ci
npm run dev
npm run build
```

The development server uses port 3001. GitHub Actions builds and deploys the static app to GitHub Pages with an npm security audit.

## Limitations

Internet access is required for video playback. Embedding availability, playback speed, captions and quality depend on YouTube and the selected video. The app does not download videos. Settings are stored per browser origin and do not automatically migrate from the previous Vercel site.

---

## 日本語

**YouTube動画を使った振り付け練習に特化したWebプレーヤー。**

[アプリを開く](https://quirune.github.io/yt-danceplayer/)

### 開発のきっかけ

ダンスの振り練習で、動画を反転したり見やすく調整したりするために画面録画をする手間をなくしたいと考え、YouTube動画をそのまま使えるD-Playerを制作しました。

### 特徴・使い方

- YouTubeのURLまたは動画IDを入力して再生。
- 左右反転、最大5倍の拡大、表示位置の調整。
- 0.25〜2倍の再生速度設定、シークバー、短時間の送り・戻し。
- タッチ・マウス操作、操作UIの表示切替。
- 動画URLと表示設定の端末内保存。

### 技術・設計

React・TypeScript・Viteを使用。埋め込みプレーヤーとのメッセージ通信で再生を操作し、ジェスチャーや拡大・移動の状態を管理します。

### 制限

動画再生にはインターネット接続が必要です。再生可否や速度・画質・字幕はYouTube側の制約に依存します。動画のダウンロード機能はありません。旧Vercel版の保存設定は自動移行されません。

## License & Attribution

Video rights belong to their respective owners. This is an independent project, not affiliated with YouTube. No open-source license is currently specified.
