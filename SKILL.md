---
name: design-fitness-gym-totonoi
description: "fitness gym / studio landing-page design study — 'totonoi' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'totonoi'-style fitness gym / studio site aesthetic. fitness gym / studioの「totonoi」テーマLPのデザイン参照スキル。"
---

# design-fitness-gym-totonoi

A landing-page **design study** for a fictional **totonoi**-theme fitness gym / studio (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「totonoi」テーマのfitness gym / studio LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'totonoi'-style fitness gym / studio site — match its palette, typography and layout discipline.
- **JP:** 「totonoi」系のfitness gym / studioサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole site in one file: markup, design tokens (`:root` in `<style>`), layout and a short script at the end. There is no separate CSS or JS file / HTML・CSS の変数・配置・JS がすべてこの 1 枚に入っている（別の CSS・JS ファイルは無い）
- `spec.md` — fixed values: button, header, spacing, text colors, motion / 決めた値の一覧
- `DESIGN_LEARNINGS.md` — why it is built this way / そう作った理由
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### 主題
- **鍛える / 痩せるではなく、整える**。煽り CTA・Before/After・派手な配色を排除
- **配色**: 墨 `#1c1a17` × 苔 `#536444` × 木目 `#8c6a4a` × 生成り `#f1ece2` × 障子 `#e8e2d3` × 石 `#b7b1a4`。木目と石は飾り専用で、文字は `#755737`・`#625d52`
- **書体**: Shippori Mincho B1（見出し・縦組み）+ Noto Sans JP（本文 300・小さな字 400、ラテン文字も）+ Klee One（引用・キャプションのみ）
- **演出**: 湯気でくもった写真と slow fade in（4 秒）、縦組み明朝、丸の水位が一段ずつ満ちていくととのうフロー図、白い麻ののれんが下りるスマホのメニュー、罫線一本の支配

## How to apply / 適用方法
1. Reuse the custom properties in `:root` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, content and photos.
3. Keep the palette, font pairing and layout discipline described above, and follow the rules below.

## 流用するときの決まり / Rules when reusing
- **水位は、順番の説明にだけ使う / Use the water level only to explain a sequence** — 段が進むほど水位を上げ、最後で満たす。ばねで寄せ、揺れが静まったら計算も止める。ボタンや別の欄には広げない。 / Raise the level step by step and fill the last one; move it with a spring and stop the loop once it settles. Do not spread it to buttons or other sections.
- **薄い写真の上の文字は、写真のほうを整える / Treat the photo, not just the text** — ぼかし（5px）と白い幕で地をならし、画面の画素で 4.5:1 を確かめる。 / Even out the photo with a 5px blur and a white veil, then check 4.5:1 on the rendered pixels.
- **木目と石の色は飾りだけ / Wood and stone tones are decoration only** — 線と印は `--mokume`・`--ishi`、文字は `--mokume-ink`・`--ishi-ink`。塗りのボタンは苔だけにする。 / Lines and marks use `--mokume` / `--ishi`; text uses the `-ink` pair. Moss is the only filled button color.
- **語の途中で折らない / Never break inside a phrase** — 見出しは `.ph`、本文は文節に `<wbr>` を置いて `word-break: keep-all`。 / Wrap heading phrases in `.ph`; put `<wbr>` between phrases in body text and use `keep-all`.
- **メニューはのれん / The menu is a noren** — 狭い画面のリンクは、縦書きの白い布を `popover` で帯の下へ下ろす。上の端はひと続きにし、帯は霞ませない。 / On phones the links are strips of white cloth with vertical text, dropped below the header as a popover; keep the top edge joined and the header clear.
- **煽らない。写真は中身で選ぶ / No pressure, and choose photos by what they show** — 「今すぐ」「無料体験」、Before/After、赤やネオンを使わない。写真は説明文と 1 枚ずつ照らし、目で見たものだけを使う。 / No urgent calls, before/after shots, red or neon. Match every photo to its caption and use only ones you have actually looked at.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
