<div align="center">

# Typelin Blog

**以 Astro 打造的個人技術部落格，從 Fuwari 主題客製而來。**

[![Site](https://img.shields.io/badge/site-typelin.me-1f6feb)](https://typelin.me)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Astro 7](https://img.shields.io/badge/Astro-7-bc52ee)
![Svelte 5](https://img.shields.io/badge/Svelte-5-ff3e00)
![Tailwind CSS 3](https://img.shields.io/badge/Tailwind%20CSS-3-38bdf8)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-f38020)

[線上網站](https://typelin.me) · [English](README.md) · [功能特色](#功能特色) · [快速開始](#快速開始)

</div>

![網站預覽](public/images/preview.png)

## 簡介

這是 [typelin.me](https://typelin.me) 的原始碼，一個以繁體中文撰寫的部落格，內容涵蓋 AI 模型、前端工程、嵌入式系統與課業筆記。以 [Fuwari](https://github.com/saicaca/fuwari) Astro 主題為基礎，改成三欄式版面，加上可收合的側欄小工具、部署在邊緣的瀏覽計數器，以及多個自訂頁面。

## 目錄

- [功能特色](#功能特色)
- [技術棧](#技術棧)
- [快速開始](#快速開始)
- [部署](#部署)
- [專案結構](#專案結構)
- [相較上游的改動](#相較上游的改動)
- [致謝](#致謝)
- [授權](#授權)

## 功能特色

- **三欄式版面**：2XL 螢幕啟用，搭配固定的文章目錄
- **可收合的側欄小工具**：個人資料、分類、標籤、行事曆、課表、時間與天氣
- **Markdown 與 KaTeX** 數學公式，Expressive Code 程式碼高亮
- **全文搜尋**、閱讀時間、標籤與四大分類
- **淺色與深色主題**，主題色相可調整
- **頁面轉場**：由 Swup 提供
- **邊緣瀏覽計數器**：Cloudflare Workers + D1
- **SEO**：sitemap、RSS 與 `robots.txt`

## 技術棧

| 層級 | 實作 |
| --- | --- |
| 框架 | Astro 7 |
| 互動元件 | Svelte 5 |
| 樣式 | Tailwind CSS 3 |
| 頁面轉場 | Swup |
| 程式碼區塊 | Expressive Code |
| 數學公式 | KaTeX |
| 檢查與格式化 | Biome |
| 託管 | Cloudflare Pages |
| 瀏覽計數 | Cloudflare Workers + D1 |

## 快速開始

**需求：** Node.js 22.12+，以及透過 Corepack 啟用的 pnpm 9。

```bash
git clone https://github.com/Typelin/fuwari.git
cd fuwari
corepack enable
pnpm install
pnpm dev                      # http://localhost:4321/
```

| 指令 | 說明 |
| --- | --- |
| `pnpm dev` | 啟動開發伺服器 |
| `pnpm build` | 建置靜態網站到 `dist/` |
| `pnpm preview` | 在本機預覽正式建置 |
| `pnpm type-check` | 執行 `astro check` |
| `pnpm verify` | 型別檢查、建置，並檢查輸出中所有站內連結 |
| `pnpm new-post <slug>` | 建立新文章骨架 |
| `pnpm lint` / `pnpm format` | 用 Biome 檢查或格式化 `src/` |

## 部署

推送到 `main` 後由 Cloudflare Pages 自動部署。

| 設定 | 值 |
| --- | --- |
| Build command | `pnpm build` |
| Build output directory | `dist` |
| Node.js 版本 | `22.12` 以上 |

要架設自己的版本，請修改 `astro.config.mjs` 的 `site`，以及 `src/config.ts` 的 `siteConfig`、`profileConfig`、`cfCounterUrl`，再替換 `src/content/posts/` 裡的文章。瀏覽計數器為選用功能，需另外部署搭配 D1 資料庫的 Worker。

## 專案結構

```text
fuwari/
├── src/
│   ├── components/           # Astro 與 Svelte 元件（導覽列、搜尋、側欄小工具）
│   │   └── widget/           # 側欄小工具：個人資料、分類、標籤、目錄、行事曆
│   ├── content/posts/        # 文章（Markdown）
│   ├── layouts/              # 頁面版型
│   ├── pages/                # 路由：文章、歸檔、關於、課表、友鏈、RSS
│   ├── plugins/              # Remark 與 Rehype 外掛
│   └── config.ts             # 網站設定
├── public/                   # 靜態資源、favicon、_headers、_redirects
├── scripts/                  # 寫作、連結檢查與瀏覽器驗證腳本
├── docs/maintenance/         # 維護紀錄
└── astro.config.mjs
```

## 相較上游的改動

Fork 自 [Misakimei233/fuwari](https://github.com/Misakimei233/fuwari)，其上游為 [saicaca/fuwari](https://github.com/saicaca/fuwari) 與 [afoim/fuwari](https://github.com/afoim/fuwari)。

| 項目 | 上游 | 本專案 |
| --- | --- | --- |
| 語言 | 英文 | 繁體中文（`zh_TW`） |
| 版面 | 兩欄式 | 三欄式，含固定目錄 |
| 側欄 | 固定展開 | 小工具可收合 |
| 分類 | 自由分類 | 四大分類：技術、課業、生活、公告 |
| Banner | 啟用 | 停用 |
| 背景 | 無 | 隨機背景圖 |
| 流量統計 | Umami | 自建 Cloudflare Workers + D1 計數器 |
| 頁面 | 首頁、歸檔、關於 | 另增課表、行事曆、友鏈、贊助 |

其他改動包含 Discord 帳號一鍵複製、行動版回到頂部按鈕、客製化頁尾，以及每篇文章的授權聲明區塊。

## 致謝

- [saicaca/fuwari](https://github.com/saicaca/fuwari)：原始的 Astro 部落格主題
- [afoim/fuwari](https://github.com/afoim/fuwari)：邊緣瀏覽計數器的實作思路
- [Misakimei233/fuwari](https://github.com/Misakimei233/fuwari)：本專案直接 fork 的版本

## 授權

程式碼沿用上游主題，以 [MIT License](LICENSE) 釋出。`src/content/` 底下的文章與圖片不在 MIT 授權範圍內，採用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)，每篇文章頁面都有標示。
