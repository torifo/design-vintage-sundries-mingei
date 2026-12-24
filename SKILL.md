---
name: design-vintage-sundries-mingei
description: "vintage sundries / zakka shop landing-page design study — 'mingei' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'mingei'-style vintage sundries / zakka shop site aesthetic. What the hand remembers. vintage sundries / zakka shopの「mingei」テーマLPのデザイン参照スキル。"
---

# design-vintage-sundries-mingei

A landing-page **design study** for a fictional **mingei**-theme vintage sundries / zakka shop (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「mingei」テーマのvintage sundries / zakka shop LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'mingei'-style vintage sundries / zakka shop site — match its palette, typography and layout discipline.
- **JP:** 「mingei」系のvintage sundries / zakka shopサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page: markup, CSS (design tokens in `:root` at the top of `<style>`) and vanilla JS (at the end of `<body>`)
- `spec.md` — decisions, sizes, colors and motion values (see 「ボタンと配置の決まり（2026-12）」)
- `DESIGN_LEARNINGS.md` — what to watch for next time
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | TSUCHI to ITO (土と糸) |
| **Persona** | mingei (Folk craft) |
| **Live Site (planned)** | `design.vintage-sundries-mingei.riumu.net` |

### Design Concept
- **Color**: Indigo `#1d3a5f` × iron-rust brown `#7a4a2d` × unbleached linen `#f3ecdc` × vermilion seal `#a8412c` (`#dc6c56` on the deep-indigo block). Grey is split: `#928a7c` for rules only, `#61594c` for text
- **Typography**: Shippori Mincho B1 (display) × Noto Serif JP (body). Body 15–16px, nothing under 12px
- **Aesthetic**: Yanagi Soetsu's mingei movement × washi paper texture × vertical-rl typesetting
- **UX**: Vertical-rl tagline (one horizontal line below 880px), store note signed with the shop seal, 4 articles ("yomimono"), and 4 "shop principles" in dark-inverted block
- **Menu**: Below 600px, a "メニュー" button (14px, 46px high, 2px corners) lowers a four-panel noren built on `popover`; from 600px the same list sits in the header
- **Signature motion**: Indigo bleeds out from one point (the icon on the menu button, bottom center on nav links) and draws back into it (`.nijimi`) — header menu only
- **Texture**: SVG washi noise with `mix-blend-mode: multiply`

### 概要
| | |
|---|---|
| **ブランド** | 土と糸（TSUCHI to ITO） |
| **ペルソナ** | mingei（民藝） |
| **公開URL（予定）** | `design.vintage-sundries-mingei.riumu.net` |

### デザインコンセプト
- **カラー**: 紺藍 × 鉄錆 × 生成り × 朱印（アクセント。深藍の上は明るい朱）。灰は飾りの線用と文字用に分ける
- **フォント**: Shippori Mincho B1（見出し）× Noto Serif JP（本文）。本文 15〜16px、いちばん小さい字も 12px
- **世界観**: 柳宗悦的民藝運動 × 和紙テクスチャ × 縦書き混在
- **UX**: 縦書きのキャッチ（880px 未満は横一行）、店主一筆（署名の横に朱印）、読みもの4本、店の信条4条（ダーク反転）
- **メニュー**: 600px 未満は「メニュー」（14px・高さ 46px・角丸 2px）で四枚の暖簾が下りる（`popover`）。600px からは同じリストを帯に並べる
- **その店らしい動き**: 一点（メニューは印、ナビは下の中央）から藍がにじみ、離すと同じ点へ戻る（`.nijimi`）。帯のメニューだけに付ける
- **テクスチャ**: SVG 和紙ノイズ＋暖色 multiply

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (Shippori Mincho B1 + Noto Serif JP)
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the custom properties in `:root` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **縦書き / Vertical text:** 一文は 1 つの要素に流す。文字ごとに `display:block` にすると 1 文字 1 列になり、頁が横にはみ出す。880px 未満は横一行に畳む。 / Keep a vertical line in one element; per-character blocks become one column each and push the page sideways. Fold it to one horizontal line below 880px.
- **折り返し / Line breaks:** 見出しと品名は `.ph`、段落は `word-break:keep-all` と `<wbr>`、わざと空ける間は空白文字でなく `.ma`。 / `.ph` for headings and item names, `word-break:keep-all` plus `<wbr>` for paragraphs, `.ma` instead of a space character for intentional gaps.
- **色 / Color:** 灰と朱は、文字に使う色（`--hai-moji`・`--shu-akari`）を飾りの色と分ける。朱は印・番号・札と、キャッチの「道具」だけに使う。 / Keep text-safe greys and vermilions separate from decorative ones; vermilion is for seals, numerals, tags and the one stressed word in the tagline.
- **メニュー / Menu:** 開け閉めは `popover` に任せ、暖簾の札は `width:100%` で列いっぱいに広げる。広い画面でもリンクは 1 組だけ。 / Let `popover` handle open and close; give the vertical panels `width:100%`; write the links once for both layouts.
- **動き / Motion:** 見せる動きは帯のメニューの藍のにじみ 1 か所。ほかは糸の下線（`.ito`）と押したときの縮みだけにし、商品の札には付けない。 / One showpiece only, the indigo bleed in the header; everything else is a thread underline and a slight press. No effects on product cards.
- **やらないこと / Avoid:** 塗りの主ボタンを足す、はみ出しを `overflow-x:hidden` で隠す、文を朱印の下に敷く。 / Do not add filled buttons, hide overflow with `overflow-x:hidden`, or run text under the seal.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
