# studio-akashi-samples

受託開発 **Studio AKASHI**（ココナラ出品ポートフォリオ用）の業種別見本サイト集です。  
他店の写真・文面やストック写真の流用は一切行わず、店名・コピー・オリジナルSVGグラフィック・CSS設計まで完全オリジナルで制作しています。

## 収録見本サイト

| No. | 業種 | ディレクトリ | ステータス | 概要 |
| :-: | :--- | :--- | :--- | :--- |
| 01 | 飲食 | [`food/`](./food/) | **第1弾 実装完了** | 架空店舗「炭火と旬菜 宵凪（YOINAGI）」（現代和食・炭火小料理ビストロ）。3ページ構成（`index.html` / `menu.html` / `reserve.html`） |
| 02 | 美容院 | [`hair/`](./hair/) | **第2弾 実装完了** | 架空店舗「HAIR & HEAD SPA 梢（KOZUE）」（ミニマルモード・北欧ナチュラル基調）。3ページ構成（`index.html` / `menu.html` / `reserve.html`）。スタイル絞り込み・詳細モーダル・スタイリスト指名予約導線を搭載 |
| 03 | ネイル | [`nail/`](./nail/) | **第3弾 実装完了** | 架空店舗「ネイルアトリエ 花影（HANAKAGE）」。4ページ構成（`index.html` / `menu.html` / `gallery.html` / `reserve.html`）。ブラッシュ×モーヴ×シャンパンゴールドの上品なデザイン |
| 07 | 幼稚園・保育園 | [`kindergarten/`](./kindergarten/) | **第7弾 実装完了** | 架空園「つむぎ坂どんぐり園」。4ページ構成（`index.html` / `about.html` / `admission.html` / `visit.html`）。明るく優しい配色と丸ゴシック、自作SVGイラスト、穏やかなスクロール演出 |

## 技術構成

- **Pure HTML5 / Vanilla CSS（4層設計：`tokens.css`, `base.css`, `components.css`, `pages.css`）/ Vanilla ES6+ JavaScript**
- ビルドステップ不要の純粋静的サイト構成（`.nojekyll` 同梱・相対パス統一で GitHub Pages や一般レンタルサーバーへそのまま配置可能）
- ビジュアルアセットは各サイトともすべて自作 SVG（`food/` 11点・`hair/` 16点・`nail/` 13点）＋ CSS グラデーション・SVGノイズフィルタで構成（外部写真不使用）

## ローカル確認手順

```bash
python3 -m http.server 8080
```

ブラウザで `http://localhost:8080/`、`http://localhost:8080/food/`、`http://localhost:8080/hair/`、`http://localhost:8080/nail/` を開いて確認できます。
