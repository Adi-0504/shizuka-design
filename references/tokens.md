# Shizuka Design Tokens

真實值，取自 Shizuka Photo（原 photolabs）`style.css` 最終 cascade（1.3.3 克制版）。不要憑印象改色；要改先改 app 再同步這裡。

## 深色（預設）

| Token | 值 | 用途 |
|---|---|---|
| `--bg` | `#14110d` | 頁面底，暖炭黑 |
| `--panel` | `#1f1b15` | 主面板，實心 |
| `--panel2` | `#1a1611` | 底欄/次面板，實心 |
| `--head` | `#201a13` | header 底 |
| `--line` | `#0f0c09` | 深分隔線 |
| `--line2` | `#3d3427` | 淺分隔線 |
| `--text` | `#ece5d8` | 主文字，暖白 |
| `--muted` | `#c9bda6` | 次文字 |
| `--faint` | `#a99a80` | 弱文字 |
| `--accent` | `#c9a35f` | 香檳金，只給主要行動/選取 |
| `--accent-dim` | `#6e5a33` | 金色暗階 |
| `--accent-glow` | `rgba(201,163,95,.4)` | 金色光暈（focus/陰影） |
| `--accent-soft` | `rgba(201,163,95,.15)` | 金色淡底（選取背景） |
| `--btn` | `#2b241a` | 按鈕底 |
| `--btn-line` | `#4a3e2b` | 按鈕邊 |
| logo 色 | `#e8d5a8` | 淺香檳金，只給 logo |
| 主要行動漸層 | `linear-gradient(135deg,#d9b877,#b08d4f)`，文字 `#1a1409` | 匯出/確認按鈕 |
| 舞台背景 | `radial-gradient(120% 90% at 50% 0%,#241d13 0%,#14110d 60%)` | 內容區微光 |
| 滑桿 accent | `#8a7a5c` | 原生 range 的克制金灰 |
| 髮絲線 | `rgba(255,255,255,.07)` | 面板段落分隔 |

## 淺色

深一點的低飽和藍，不用純白、不刺眼。

| Token | 值 | 用途 |
|---|---|---|
| `--bg` | `#d8dee5` | 頁面底 |
| `--panel` | `#e3e8ee` | 主面板 |
| `--panel2` | `#dde3ea` | 次面板 |
| `--head` | `#e6ebf0` | header 底 |
| `--line` | `#bcc7d2` | 分隔線 |
| `--line2` | `#9fb0c0` | 邊框 |
| `--text` | `#1c2a38` | 主文字 |
| `--muted` | `#46596d` | 次文字 |
| `--faint` | `#687c90` | 弱文字 |
| `--accent` | `#2e5f8a` | 低飽和深藍 |
| `--accent-dim` | `#7fa3c0` | 藍暗階 |
| `--btn` | `#e9edf2` | 按鈕底（非純白） |
| `--btn-line` | `#9fb0c0` | 按鈕邊 |
| `--on-accent` | `#eef1f5` | 強調色上的文字 |
| `--shadow` | `rgba(22,40,60,.08)` | 淺色陰影 |

## 字體

- 內文/UI：`"Noto Sans TC",system-ui,sans-serif`，body 15px、按鈕 14px、小字 13px。
- 標題（logo/面板標題/空狀態大標）：`"Noto Serif TC","Songti TC",serif`。面板標題 12px、muted；空狀態大標 44px。
- 數字：`font-variant-numeric:tabular-nums`。
- 圖示：Lucide，15px，`vertical-align:-3px`，按鈕內右距 5px。

## 圓角

| 元素 | 值 |
|---|---|
| 按鈕 | `999px`（膠囊） |
| 輸入框/select/textarea | `12px` |
| 卡片/縮圖/工具列 | `16px` |
| 清單列 | `12px` |
| 對話框 | `20px` |
| 畫布 | `14px` |
| 浮動操作條 | `18–22px` |

## Liquid Glass（只用浮動層）

```css
background:rgba(38,31,21,.55);
backdrop-filter:blur(18px) saturate(160%);
-webkit-backdrop-filter:blur(18px) saturate(160%);
border:1px solid rgba(232,213,168,.22);
box-shadow:inset 0 1px 0 rgba(255,255,255,.18),0 8px 32px rgba(0,0,0,.35);
```

適用：header、工具列、對話框、浮動操作條、toast。
不適用：主面板（實心 `#1f1b15`）、底欄（實心 `#1a1611`）、內容卡片。

## 間距與觸控

- 面板 padding `14px 16px`；段落標題 `margin:20px 0 8px`；控制列 `margin:6px 0`。
- 網格 `gap:14px;padding:16px`。
- 手機（≤820px）：按鈕 min-height 52px、padding `12px 16px`、字 15px；滑桿列高 72px、thumb 36px、track 10px；清單列 min-height 52px。
- 桌面滑桿：列高 38px、thumb 24px、track 6px。
- 標籤寬 80–84px，值欄 58–64px 靠右。

## 動效

- 進場 `plFade`：`from{opacity:0;transform:translateY(6px)}`，`.45s cubic-bezier(.22,1,.36,1)`。
- 按鈕 `transition:all .25s cubic-bezier(.22,1,.36,1)`；`:active{transform:scale(.97)}`。
- 主要行動光澤：`linear-gradient(115deg,transparent 30%,rgba(255,255,255,.35) 50%,transparent 70%)`，hover 平移掃過。
- `prefers-reduced-motion:reduce` 時全部動畫/transition 關閉。
