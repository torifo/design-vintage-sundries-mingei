# 土と糸 — vintage-sundries/mingei Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-23
**Updated:** 2026-12-23

---

## 1. Overview

### Problem Statement
古道具・民藝に関心のある30〜40代の生活者は、量産的なECサイトでは古道具の「気配」や「ものの履歴」が伝わらず、購買決定の手前で離脱する。柳宗悦の説いた「用の美」というキー思想と、現代のWeb UI 言語の間に橋渡しが必要である。

### Goal
民藝運動の世界観を出発点に、和紙の質感・印章・縦書き混在の組版・落ち着いた藍×鉄錆×生成りの配色で構築した架空店舗「土と糸（TSUCHI to ITO）」を実装し、古道具の Web ストアフロントが持ち得る最も静謐な形を検証する。

### Non-Goals
- 実際の在庫検索 ・ カート ・ 決済機能
- 商品写真の撮影フロー
- CMS 連携

### Background
- 土と糸は本デザイン研究のために作成した架空店舗であり、実在のギャラリー ・ 店舗 ・ 商品ではない
- `vintage-sundries/mingei` フォルダ、`design.vintage-sundries-mingei.riumu.net` 独自ドメイン予定
- 同シリーズ4作の中で「静謐 ・ 縦書き混在 ・ 明朝主体」の唯一のサイト

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 古民家暮らしの30代編集者（林 美咲想定） | ページを開いた瞬間に「民藝らしさ」を感じたい | 「ここで買えば暮らしと馴染む」と直感できる |
| US-02 | 同上 | 作り手の人物像を読みたい | 道具の背景を理解した上で選びたい |
| US-03 | 同上 | 店主のエッセイ（読みもの）に触れたい | 価格より前に世界観に共鳴したい |
| US-04 | 同上 | スマートフォンでもじっくり読みたい | 通勤・休日いずれでも没入できる |

### Acceptance Criteria

**US-01:**
- WHEN ページが読み込まれた THEN 縦書きキャッチコピー＋大型明朝の主題が現れる
- WHEN 表示後 THEN 和紙ノイズ＋藍×鉄錆×生成りで「印刷物のような」第一印象がある

**US-02:**
- WHEN 作り手セクションに到達した THEN 3名分の名前 ・ 工房名 ・ 経歴が読める
- WHEN 各人物の文章を読んだ THEN 道具との関係性が描写されている

**US-03:**
- WHEN 読みものセクションに到達した THEN 4本以上のエッセイが、章番号＋年月日と共に並ぶ
- WHEN タイトルを見た THEN 商業文ではなく随筆的トーンであると分かる

**US-04:**
- WHEN 360px 幅で閲覧した THEN 縦書きのキャッチは左から読む横一行に畳まれ、どの文字も右端で切れない
- WHEN 「メニュー」を押した THEN 暖簾が下り、行き先を選ぶと上がってその節へ移る

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | 縦書きヒーロー文＋大型明朝主題 | P0 | writing-mode: vertical-rl（880px 以上）。1 つの要素に流す |
| FR-02 | 和紙ノイズ＋暖色オーバーレイ | P0 | SVG feTurbulence multiply |
| FR-03 | 引用ブロック（柳宗悦） | P0 | 中央寄せ、出典付き |
| FR-04 | 道具棚（商品6点、SVGイラスト） | P0 | 入荷・藍・古布タグ |
| FR-05 | 作り手セクション（3名） | P0 | 工房バッジ付 |
| FR-06 | 読みもの（エッセイ4本） | P1 | 縦書き章番号 |
| FR-07 | 店の信条（4条） | P1 | ダーク反転セクション |
| FR-08 | 店の案内＋訪う一筆 | P0 | 店主印スタンプ含む |
| FR-09 | スクロールリビール（上方移動） | P1 | 移動量 20px、1.2s。速く送って通り過ぎた分も出す |
| FR-10 | ヘッダー（明朝ロゴ・4 項目のナビ） | P0 | sticky なし。600px 未満は「メニュー」で開く暖簾 |
| FR-11 | モバイル対応（360px 基準） | P0 | 縦書きのキャッチは 880px 未満で横一行に |

---

## 4. Architecture

```
mingei/index.html
├── <header>                       # 明朝ロゴ＋4項目ナビ（狭い画面は暖簾）
├── <section class="hero">         # 縦書き＋大型主題
├── <section class="quote">        # 柳宗悦引用
├── <section id="tana">            # 道具棚 6商品
├── <section id="tsukurite">       # 作り手 3名
├── <section id="yomu">            # 読みもの 4本
├── <section id="shinjou">         # 信条 4条（ダーク反転）
├── <section id="otonau">          # 店の案内＋店主印
└── <footer>                       # 店名＋頁の中へのリンク 5 つ
```

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected |
|----------|--------|-----------|----------|
| テーマ | ライト（暖） | 民藝の素材感 | ダーク（骨董と被る） |
| 主書体 | Shippori Mincho B1 | 民藝書物の組版 | 游明朝（CDN無し） |
| 書字方向 | 横＋縦混在 | 暦・印章の語彙 | 全縦書き（可読性低下） |
| 装飾 | 印章＋朱の四角 | 民藝の押印文化 | スタンプ・テープ |
| アクセント | 朱（#a8412c）。深藍の上だけ明るい朱（#dc6c56） | 印章色。暗い地でも番号が読める | 蛍光・派手色 |
| アニメ | 静謐な fadeup ＋ 帯のメニューだけ藍がにじむ | 民藝の節度。見せる動きは 1 か所 | 強いスライド、商品の札への演出 |

---

## 5. Design System

### Color Palette
```css
--ai:#1d3a5f;      /* 紺藍 */
--ai-fukai:#0f2238;
--sabi:#7a4a2d;     /* 鉄錆 */
--sabi-asa:#a86b48;
--kinari:#f3ecdc;   /* 生成り */
--washi:#ece2cf;
--sumi:#1a1714;
--sumi-hon:#3b3732;  /* 墨（本文） */
--kusa:#5a6b3e;
--shu:#a8412c;       /* 朱印 */
--shu-akari:#dc6c56; /* 深藍の上の朱 */
--hai:#928a7c;       /* 灰（飾りの線だけ） */
--hai-moji:#61594c;  /* 灰（文字） */
```

### Typography
```css
--font-mei:'Shippori Mincho B1','Noto Serif JP',serif;     /* 見出し ・ 数字 */
--font-honbun:'Noto Serif JP',serif;                       /* 本文 */
```

### Texture & Motion
```css
/* 和紙ノイズ */
body::before {
  background: url("...feTurbulence baseFrequency=.85...");
  mix-blend-mode: multiply;
  opacity: .55;
}

/* リビール */
@keyframes fadeup { from { opacity:0; transform: translateY(20px) } to { opacity:1; transform: none } }
.reveal { animation: fadeup 1.2s cubic-bezier(.2,.7,.2,1) both }
```

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタン | 帯の「メニュー」だけ。文字 14px・高さ 46px・太さ 700・角丸 2px。塗りの主ボタンは置かない |
| 頭の帯 | 高さは 600px 未満 76px、600px 以上 96px。狭い画面は店名と「メニュー」の 1 行、広い画面は同じ 4 項目を横に並べる |
| 暖簾 | `popover`。竿から 4 枚が 0.28 秒で下りる。札は高さ 196px・縦書き 20px・紺藍に生成り |
| 節の間隔 | 880px 未満 56px、880px 以上 88px（`--setsu`）。見出しと中身の間は 28px と 40px（`--mida`）。左右の余白は全部の節で同じ（`--yoko`、19〜48px） |
| 段の切り替え | 600px（帯・章見出しが横並び）と 880px（縦書きのキャッチ、2〜3 列）の 2 つ |
| 文字の大きさ | 本文 15〜16px。英字の添え書きと札も 12px を割らない |
| 文字の色 | 見出し `--sumi`、本文 `--sumi-hon`、灰 `--hai-moji`（和紙の上で 5.4:1）、深藍の上の朱 `--shu-akari`（4.8:1）。`--hai` は飾りの線だけ |
| 折り返し | 見出しと商品名は `.ph`、段落は `word-break:keep-all` と `<wbr>`。わざと空ける間は空白文字でなく `.ma` |
| 挿絵 | 品名の決め手を必ず描く（鉢は飛び鉋の刻み、小壺は草花、文机は脚と木目、古布袷は麻の葉と裏地）。線は 1〜1.5、影は墨の 2 割、色は店の色だけ |
| その店らしい動き | 藍のにじみ（`.nijimi`）。手本は UI Moments の Ink Switch。狭い画面は「メニュー」、広い画面はナビの 4 項目。広がる 0.35 秒 `cubic-bezier(.2,.75,.25,1)`、戻る 0.26 秒 `cubic-bezier(.5,0,.3,1)` |
| ほかの動き | 店名とフッターのリンクは下線が 0.3 秒で引かれる（`.ito`）。押すと 0.97 倍。動きを減らす設定では全部止める |

---

## 9. Testing Strategy

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | 縦書きヒーロー位置、商品グリッド6枚、引用中央配置 |
| Mobile (360px) | 右端で切れる文字が 0、キャッチが左から読める、暖簾の開閉、商品1カラム化 |
| アニメ | fadeup × IntersectionObserver で順次出現 |
| ホバー | ナビだけ藍がにじむ。商品カードには付けない（民藝らしい節度） |
| フォント | Shippori Mincho B1 / Noto Serif JP 正常適用 |

---

## 10. Implementation Notes

- **縦書き**: `writing-mode: vertical-rl` を hero と章番号、エッセイ番号に限定して採用
- **和紙テクスチャ**: SVG `feTurbulence` を `position:fixed` 疑似要素に重ね、暖色チャートで合成
- **印章モチーフ**: `border:2px solid var(--shu)` + `border-radius:50%` + `transform: rotate(-8deg)` のスタンプを店主の署名の横に配置
- **章番号**: 「壹 ・ 貳 ・ 參 ・ 肆」の旧字を採用し、商業性ではなく書物的トーンを強調
- **縦書きのキャッチ**: `.hero-tate` は 1 つの要素に文を流す。文字ごとに `display:block` にすると 1 文字が 1 列になり、列の幅（430px）が頁全体を押し広げる。880px 未満は横一行で主題の上に置く
- **店主印**: 署名の横に捺す。文の上に重ねない

---

## 11. Open Questions

| # | Question | Status |
|---|----------|--------|
| 1 | 商品の SVG イラストを将来的に写真へ差し替えるか | Open |
| 2 | 「読みもの」を個別ページとして展開するか | Open |
| 3 | 信条セクションの ダーク反転は他ペルソナと差別化できているか | Confirmed |

---

## References

- [navigator README](../README.md)
- Font: [Shippori Mincho B1](https://fonts.google.com/specimen/Shippori+Mincho+B1), [Noto Serif JP](https://fonts.google.com/noto/specimen/Noto+Serif+JP)
- Inspiration: 日本民藝館図録 ・ 河井寛次郎記念館 ・ 柳宗悦『工藝の道』
