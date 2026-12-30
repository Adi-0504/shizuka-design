# Shizuka Design

Shizuka Photo 的設計語言，做成 agent skill。炭黑底、香檳金、serif 只用標題、圓角膠囊按鈕、Liquid Glass 只用浮動層——克制，不 AI 感。

The design language of Shizuka Photo as an agent skill: warm charcoal, champagne gold used only for the primary action and selection, serif for titles only, pill buttons, Liquid Glass on floating layers only, solid panels. Restrained, never AI-looking.

## 安裝 / Install

Claude Code / 相容 agent skills 的工具：

```bash
git clone https://github.com/Adi-0504/shizuka-design ~/.claude/skills/shizuka-design
```

或把本 repo 放進你的 skills 目錄，確保 `SKILL.md` 在 `shizuka-design/` 之下。

Or clone into your agent's skills directory so `SKILL.md` sits under `shizuka-design/`.

## 內容 / Contents

- `SKILL.md` — 設計鐵則與交付檢查清單，agent 會自動載入。
- `references/tokens.md` — 真實色票、字體、圓角、間距、動效值，取自 Shizuka Photo 的 `style.css`。

## 範例 / Example

> 用 shizuka-design 幫我做一個照片匯出對話框

agent 會照鐵則做：實心面板、膠囊按鈕、金色只給「匯出」、serif 標題、Lucide 圖示、沒有多餘註解、手機觸控 ≥52px。

> Build a settings page with shizuka-design

Expect: charcoal background, solid panels, gold only on the primary action, serif page title, sans UI, no emoji icons, no purple gradients.

## 來源 / Origin

這套風格在 Shizuka Photo（免費線上修圖，照片不上傳）上迭代了三十多版才定下來：每一條規則背後都是一次「太 AI」「太方」「金色太多」的實際修正。參考過 STARLUX 的設計語言氣質，但不含任何品牌 logo、商標或航空元素。

Refined over thirty-plus versions of Shizuka Photo. Every rule comes from a real correction — too AI-looking, too square, too much gold. Inspired by a design-language mood only; contains no brand logos, trademarks, or themed gimmicks.
