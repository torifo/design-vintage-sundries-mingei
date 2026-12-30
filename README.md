[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# TSUCHI to ITO — design-vintage-sundries-mingei

> **"What the hand remembers."**

A design study exploring a fictional mingei (Japanese folk-craft) sundries shop — targeting **a 34-year-old freelance editor living in a Kominka (old folk house)** who reveres Yanagi Soetsu's philosophy of *yo no bi* (the beauty of usefulness) and wants tools that age with daily use.

TSUCHI to ITO is a fictional shop created for this design study. It is not a real shop, store, or product.

## Overview

| | |
|---|---|
| **Brand** | TSUCHI to ITO (土と糸) |
| **Persona** | mingei (Folk craft) |
| **Live Site** | [design.vintage-sundries-mingei.riumu.net](https://design.vintage-sundries-mingei.riumu.net/) |

## Design Concept

- **Color**: Indigo `#1d3a5f` × iron-rust brown `#7a4a2d` × unbleached linen `#f3ecdc` × vermilion seal `#a8412c` (`#dc6c56` on the deep-indigo block). Grey is split: `#928a7c` for rules only, `#61594c` for text
- **Typography**: Shippori Mincho B1 (display) × Noto Serif JP (body). Body 15–16px, nothing under 12px
- **Aesthetic**: Yanagi Soetsu's mingei movement × washi paper texture × vertical-rl typesetting
- **UX**: Vertical-rl tagline (one horizontal line below 880px), store note signed with the shop seal, 4 articles ("yomimono"), and 4 "shop principles" in dark-inverted block
- **Menu**: Below 600px, a "メニュー" button (14px, 46px high, 2px corners) lowers a four-panel noren built on `popover`; from 600px the same list sits in the header
- **Signature motion**: Indigo bleeds out from one point (the icon on the menu button, bottom center on nav links) and draws back into it (`.nijimi`) — header menu only
- **Texture**: SVG washi noise with `mix-blend-mode: multiply`

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (Shippori Mincho B1 + Noto Serif JP)
- No framework, no build step — GitHub Pages ready

## Spec

See [spec.md](./spec.md) for the full design specification.

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-vintage-sundries-mingei
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-vintage-sundries-mingei
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-vintage-sundries-mingei`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

This repository is one of four design studies under the **vintage-sundries persona series**:

| Persona | Brand | Aesthetic |
|---------|-------|-----------|
| **mingei** | TSUCHI to ITO | Folk craft, yo no bi, washi |
| showa-retro | KISSA MIKAZUKI | Showa kissaten, city pop |
| zakka | hibi-zakka | Natural wa-modern, handcraft |
| kottou | IKKOKU | Edo antiques, museum-grade |

Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# 土と糸 — design-vintage-sundries-mingei（日本語）

> **「手が憶えてくれる道具を」**

ヴィンテージ雑貨 ・ デザイン研究シリーズの民藝ペルソナ。**34歳・古民家暮らしのフリーランス編集者**——柳宗悦の「用の美」を信条にし、日々の暮らしと共に育つ道具を求める層——に特化した架空店舗「土と糸（TSUCHI to ITO）」のサイトです。

土と糸は本デザイン研究のために作成した架空店舗です。実在の店舗・商品ではありません。

## 概要

| | |
|---|---|
| **ブランド** | 土と糸（TSUCHI to ITO） |
| **ペルソナ** | mingei（民藝） |
| **公開URL** | [design.vintage-sundries-mingei.riumu.net](https://design.vintage-sundries-mingei.riumu.net/) |

## デザインコンセプト

- **カラー**: 紺藍 × 鉄錆 × 生成り × 朱印（アクセント。深藍の上は明るい朱）。灰は飾りの線用と文字用に分ける
- **フォント**: Shippori Mincho B1（見出し）× Noto Serif JP（本文）。本文 15〜16px、いちばん小さい字も 12px
- **世界観**: 柳宗悦的民藝運動 × 和紙テクスチャ × 縦書き混在
- **UX**: 縦書きのキャッチ（880px 未満は横一行）、店主一筆（署名の横に朱印）、読みもの4本、店の信条4条（ダーク反転）
- **メニュー**: 600px 未満は「メニュー」（14px・高さ 46px・角丸 2px）で四枚の暖簾が下りる（`popover`）。600px からは同じリストを帯に並べる
- **その店らしい動き**: 一点（メニューは印、ナビは下の中央）から藍がにじみ、離すと同じ点へ戻る（`.nijimi`）。帯のメニューだけに付ける
- **テクスチャ**: SVG 和紙ノイズ＋暖色 multiply

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN（Shippori Mincho B1 + Noto Serif JP）
- ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。デザイン判断の経緯は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

ヴィンテージ雑貨 ・ ペルソナシリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。
