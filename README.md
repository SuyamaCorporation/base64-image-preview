# Base64 画像プレビュー
- rank: 472
- category: I-utility
- track: practical
- 概要: base64 文字列 ↔ 画像 双方向変換。data:URL からプレビュー表示、画像ファイルから base64 生成。出力形式 PNG/JPEG/WebP 切替+JPEG/WebP 圧縮率調整可。

## 使い方
1. 上部タブで「base64 → 画像」または「画像 → base64」を選択。
2. base64 → 画像: textarea に `data:image/...;base64,...` を貼付しプレビュー確認。
3. 画像 → base64: ファイル選択 or ドラッグ&ドロップ（最大 5MB）。
4. 出力形式タブ（PNG/JPEG/WebP）切替で再エンコード。JPEG/WebP は圧縮率スライダ調整。
5. 「コピー」で base64 をクリップボードへ転送、最近 5 件として履歴保存。

## 仕様
- 静的 SPA・Tailwind CDN・localStorage 永続化
