# Typography Playground

- **スラグ**: typography-playground
- **カテゴリ**: P:art-experimental
- **配分バケット**: visual
- **スコア**: F=10 N=8 V=7 FUN=9 R=1 / 総合=8.9

## 機能要旨

テキスト入力 + 大型グラデーション表示の文字芸プレイグラウンド。スライダーで文字サイズ（24-240）/ 字間（-10〜50）/ 行間（0.8-2.0）/ font-weight（100-900）/ 影強度（0-40）/ グラデーション 2 色 / font-family（sans/serif/mono/cursive）を制御。6 種プリセット（poster/cyber/elegant/grunge/neon/handwritten）で配色とパラメータを一括変更、cyber プリセット時はグリッチアニメ自動発動。生成 CSS 出力 + クリップボードコピー + 全画面プレビュー対応。

## 使い方

1. テキスト入力欄に表示したい文字を入力
2. プリセット 6 種から雰囲気を選ぶ
3. スライダーと色ピッカーで細部を調整
4. 「コピー」で .typo クラスの CSS をクリップボードへ
5. 「全画面」でプレビューを Fullscreen API 表示
6. 全設定は自動 localStorage 保存

## localStorage キー一覧

- `typography-playground:saved` — `{text, preset, size, letter, lineH, weight, shadow, c1, c2, family}`

## ビジュアル要件 (v1.2)

- ベース zinc-900 + プリセットで `--bg-1/--bg-2` CSS 変数を切替（背景 transition 0.6s）
- 文字に linear-gradient + -webkit-background-clip: text
- text-shadow グロー
- 文字 hover で -2deg 回転
- cyber プリセット時 0.4s glitch アニメ（RGB ずらし + 振動）

## アクセシビリティ最低限 (v1.2)

- 全 input / select / button に `aria-label`
- プレビュー `aria-live="polite"`
- Toast `role="status"`
- Tab で全要素到達可

## 外部依存

- Tailwind CDN のみ
- 外部 API / Google Fonts なし（システムフォントスタックのみ）
- Clipboard API（navigator.clipboard.writeText・標準ブラウザ API）

## 起動方法

`index.html` をブラウザで開く。
