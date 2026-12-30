---
name: shizuka-design
description: Shizuka Photo 的設計語言 — charcoal 炭黑底 + champagne gold 香檳金、serif 只用標題、圓角膠囊按鈕、Liquid Glass 只用浮動層、實心面板、金色只給匯出與選取。做任何 Shizuka Photo / Quokka Studio 的 app、網頁、PWA 介面，或使用者要求「我們的設計風格」「不要看起來太 AI」時使用。
---

# Shizuka Design

Shizuka Photo（原 photolabs）的設計語言。核心一句話：**克制**。深炭黑打底、香檳金只出現在該出現的地方、其餘全部退後。看起來像一件做工好的工具，不像 AI 生成的範本。

色票、字體、間距、圓角的真實值在 [references/tokens.md](references/tokens.md)，動手前先讀，不要憑印象調色。

## 鐵則

1. **Charcoal + champagne gold**：深色模式底色是帶暖意的炭黑（`#14110d`），不是純黑、不是冷灰。金色 `#c9a35f` 是唯一的強調色。
2. **金色只給兩件事**：主要行動（匯出/確認）和目前選取狀態。標題、邊框、圖示、裝飾一律不用金色。金色出現太多就廉價，這是實際踩過的坑。
3. **Serif 只用標題**：logo、面板標題、空狀態大標用 `"Noto Serif TC","Songti TC",serif`。內文、按鈕、工具 UI 全部 sans（`"Noto Sans TC",system-ui,sans-serif`）。整頁 serif 會讓工具感消失。
4. **圓角，不要方形按鈕**：按鈕膠囊形 `border-radius:999px`，輸入框 12px，卡片/縮圖 16px，對話框 20px。方角配 serif 被使用者直接評「好醜」，不要再試。
5. **Liquid Glass 只用浮動層**：header、工具列、對話框、浮動操作條可以半透明毛玻璃（`backdrop-filter:blur(18px) saturate(160%)`）。**面板和底欄必須實心**（`#1f1b15` / `#1a1611`），不透、不糊。全部玻璃 = 全部在搶戲。
6. **不要 AI 感**：禁止紫色漸層、發光卡片、emoji 當圖示、每顆按鈕一樣重、空狀態只有一行小字。次要按鈕透明退後，主要行動才有顏色；面板要有層級，不要等重。
7. **淺色模式**：深一點的低飽和藍（底 `#d8dee5`、強調 `#2e5f8a`），**不用純白**，不刺眼。淺色不是深色的反相，是另一套藍灰。
8. **圖示用 Lucide**，不用 emoji、不用自繪劣質 SVG。圖示 15px、跟文字同色或 muted。
9. **少註解**：介面不放說明文字、提示標籤、教學文案。功能靠命名和位置自己說話。真的需要說明就放「關於」裡。
10. **大觸控**：手機按鈕 min-height 52px，滑桿列高 72px、thumb 36px、整列都是命中區。滑桿預設值 0，拖動不跳值。
11. **更新直接彈出**：PWA 有新版就直接彈提示並更新，不要讓使用者自己去找更新按鈕，也不要在編輯中途 reload 掉內容。
12. **參考品牌只搬設計語言**：這套風格參考過 STARLUX 的設計語言（炭黑/香檳金/serif/寬字距），但**不放任何 logo、商標、航空元素或噱頭**（登機證卡片、艙等命名、廣播音效都不要）。搬的是氣質，不是身分。

## 動效

- 進場：`plFade .45s cubic-bezier(.22,1,.36,1)`，淡入 + 上移 6px。
- 按鈕：`transition:all .25s cubic-bezier(.22,1,.36,1)`，按下 `transform:scale(.97)`。
- 主要行動按鈕可以有一道金屬光澤掃過（hover 時 `linear-gradient(115deg,transparent 30%,rgba(255,255,255,.35) 50%,transparent 70%)` 平移），只給這一顆。
- 一律尊重 `prefers-reduced-motion`：關掉動畫與 transition。
- 不要彈跳、不要旋轉、不要無限循環的裝飾動畫。

## 層級與版面

- 一個主面板，不要左右雙面板。手機：內容在上、面板變底部抽屜，調整時照片永遠看得到、即時更新。
- 面板標題小、muted、serif，段落之間用髮絲線 `rgba(255,255,255,.07)` 分隔，不用色塊。
- 空狀態要有大標（serif 44px）+ 一句話，不要小字孤零零躺在黑底上。
- 數字用 `font-variant-numeric:tabular-nums`，滑桿值不跳動。

## 檢查清單（交付前逐項看）

- [ ] 金色只出現在主要行動 + 選取狀態？
- [ ] serif 只在標題？
- [ ] 沒有方形按鈕？
- [ ] 玻璃只在浮動層，面板實心？
- [ ] 淺色模式沒有純白？
- [ ] 圖示全是 Lucide，沒有 emoji？
- [ ] 介面沒有多餘註解文字？
- [ ] 手機觸控目標 ≥52px，滑桿好拖？
- [ ] reduced-motion 有處理？
- [ ] 沒有任何品牌 logo/商標/主題噱頭？
