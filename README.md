# 蒼 — AOI WELLNESS HOUSE

`fitness-gym` シリーズ 4 番目、**「整える」ペルソナ**のための架空ウェルネスハウス。サウナ・水風呂・外気浴・ピラティス・瞑想を主軸にした retreat 型ジムを、日本の「ととのう」文化と Aman Spa 的な静寂表現の交点に置いてデザインしました。

## 主題

- **鍛える / 痩せるではなく、整える**。煽り CTA・Before/After・派手な配色を排除
- **配色**: 墨 `#1c1a17` × 苔 `#536444` × 木目 `#8c6a4a` × 生成り `#f1ece2` × 障子 `#e8e2d3` × 石 `#b7b1a4`。木目と石は飾り専用で、文字は `#755737`・`#625d52`
- **書体**: Shippori Mincho B1（見出し・縦組み）+ Noto Sans JP（本文 300・小さな字 400、ラテン文字も）+ Klee One（引用・キャプションのみ）
- **演出**: 湯気でくもった写真と slow fade in（4 秒）、縦組み明朝、丸の水位が一段ずつ満ちていくととのうフロー図、白い麻ののれんが下りるスマホのメニュー、罫線一本の支配

## セクション

1. Hero — 縦組み「ととのう」+ 湯気フェードイン
2. 五つの間（施設紹介）— サウナ／水風呂／外気浴／ピラティス／瞑想
3. ととのうまでの順序 — 入浴 → サウナ → 水風呂 → 外気浴 → 休
4. 週間クラス表
5. ご利用案内（料金）— ドロップイン / 月会員 / 個室会員
6. 哲学（「整えるとは、引いていく時間である」）
7. 案内する人 — 整え手・呼吸案内人
8. アクセス・営業・持ち物
9. 招き CTA（ご予約 / 見学のご案内）

## 参照

- [Aman Spa](https://www.aman.com/spa) — retreat の静寂と自然素材の写真扱い
- [zen place pilates](https://zenplace.co.jp/) — 「整える」の語り口
- [SaunaLab](https://saunalab.jp/) — サウナ文化サイトのトーン
- [seasidebookshop/fuyunagi](https://github.com/torifo/design-seasidebookshop-fuyunagi) — 和の静の構造
- [vintage-sundries/mingei](https://github.com/torifo/design-vintage-sundries-mingei) — 縦組み・余白・明朝の系譜

## 公開

GitHub Pages にて公開済（HTTPS 強制 ON、Let's Encrypt 証明書 approved）。

- **Live**: <https://design.fitness-gym-totonoi.riumu.net/>
- **Repo**: <https://github.com/torifo/design-fitness-gym-totonoi>


## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-fitness-gym-totonoi
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-fitness-gym-totonoi
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-fitness-gym-totonoi`). / エージェント再起動後、`description` に基づき自動マッチします。
