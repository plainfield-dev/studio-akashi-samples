# ダンス教室見本サイト（第4弾）

明石エリアで K-POP ダンス・ジャズダンスを教える子ども〜大人向け架空スクール「DANCE STUDIO AOLA（アオラ）」の4ページ構成見本サイトです（Studio AKASHI ポートフォリオ用）。

- `index.html` トップ（オープニング演出・コンセプト・2大ジャンル・世代別案内・料金ハイライト・講師プレビュー・アクセス）
- `lessons.html` レッスン・料金（レッスン構成・アクセシブルタブ切り替え式料金表・割引・オプション）
- `schedule.html` スケジュール・クラス紹介（ジャンル＆対象絞り込み・クラス詳細モーダル・週間時間割・講師紹介）
- `trial.html` 体験・問い合わせ（体験の流れ・静的デモ申込フォーム・FAQ アコーディオン）
- CSS は 4層設計（`css/tokens.css` / `base.css` / `components.css` / `pages.css`）、JavaScript は `js/main.js`（Vanilla ES6+）
- 開いた瞬間のヒーロー演出・スクロール連動の表示演出（`IntersectionObserver` + スタガー + スクロール進捗バー）を実装し、`prefers-reduced-motion` に配慮
- ビジュアルはすべて自作 SVG（`assets/svg/` 全16点）。写真素材・AI生成画像は不使用
- 掲載している店名・住所・電話番号・地図・人物（講師名）・スケジュール等はすべてポートフォリオ用の架空情報です
