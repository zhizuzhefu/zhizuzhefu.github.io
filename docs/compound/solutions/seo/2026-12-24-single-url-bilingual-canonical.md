---
title: 单路径双语静态站 Canonical 与 Sitemap 统一规范
date: 2026-12-24
tags: [seo, canonical, hreflang, sitemap, robots, clean-url]
files: ["**/*.html", "**/sitemap.xml", "robots.txt", "assets/clean-url.js"]
applies_when: ["新增子站或静态页面", "修改 HTML head SEO/OG 标签或脚本顺序", "调整双语 URL 参数或兼容跳转页", "更新 sitemap.xml 或 robots.txt"]
rules: [R-0da5, R-7b0c]
---

## 原以为 → 实际
原以为单路径双语静态站（通过 JS 读取 `?lang=en` / `localStorage` 原地切换语言）可以在 HTML `<link rel="alternate" hreflang="...">` 和 `sitemap.xml` `<xhtml:link>` 中声明 `?lang=en` 变体，同时将 `canonical` 指回无参 URL；且新增子站只需复制静态模板即可。

实际 Google Search Console 要求 `hreflang` 集群内的每个 URL 自引用 `canonical`：将 `?lang=en` 放入 `hreflang` 却把 `canonical` 指回无参 URL 会造成信号冲突，叠加部分子页缺失 `canonical`（如 `zouqi/feedback.html` 等）、`codebaby/en/*.html` 同时出现 `noindex` 与 `?lang=en` `canonical`、以及 `clean-url.js` 在 `<link rel="canonical">` 之前执行 `history.replaceState`，共同触发 GSC `"Duplicate without user-selected canonical"` Validation Failed。此外，新增子站（如 `blueradar/`、`clearloupe/`、`formfill/`）容易遗漏 `/assets/clean-url.js`、`<meta name="robots">` 与根目录 `robots.txt` 的 `Sitemap:` 注册。

## 做法
1. **单路径双语统一无参 Canonical（`R-0da5`）**：
   - 全站可索引页面采用单路径双语策略，移除所有 HTML `<link rel="alternate" hreflang="...">` 与 `sitemap.xml` 中的 `<xhtml:link rel="alternate" ...>`（含 `xmlns:xhtml` 命名空间）。
   - 目录首页 `canonical`、`og:url`、`sitemap.xml` `<loc>` 统一以 `/` 结尾且不含 `index.html`；非首页以 `.html` 结尾且不含 `?lang=`。
   - 历史兼容跳转页（如 `codebaby/en/*.html`）保留 `<meta name="robots" content="noindex">` 与跳转脚本，移除 `<link rel="canonical">`。
2. **Head 顺序与新增子站清单（`R-7b0c`）**：
   - `<head>` 顺序保持 `/assets/analytics.js`（若存在） → `<link rel="canonical">`（配一致的 `og:url` 与 `<meta name="robots">`） → `/assets/clean-url.js` → `i18n.js` → 样式表，避免 `clean-url.js` 的 `history.replaceState` 在 `canonical` 声明前改写 URL。
   - 新增或增删子站/页面时，同步检查对应子站 `sitemap.xml` `<loc>` 与磁盘可索引 HTML 一一对应，并在根目录 `robots.txt` 补齐 `Sitemap:` 声明。

## 没走通的路
- 在单路径静态站（同一份 HTML 通过 `i18n.js` 原地切换）上用 `?lang=en` 作为 `hreflang` 变体：由于没有独立的英文静态页去自引用 `?lang=en` `canonical`，与无参 `canonical` 必然产生互相矛盾的索引信号；若未来需要独立语言索引，必须拆出真正独立的静态 URL 目录并各自自引用 `canonical`。

## 证据
- `shellcove/i18n.js`（单路径 `?lang=` / `localStorage` 原地切换设计）
- `assets/clean-url.js`（通过 `window.history.replaceState` 规范化 `/index.html` 与追踪参数）
- commit `632e30a`（修复 80 个文件：补齐 `robots.txt` 中 `blueradar`/`clearloupe`/`formfill` 的 Sitemap、清理 9 个 `sitemap.xml` 的 `xhtml:link`、统一 71 个可索引 HTML 的 `canonical`/`og:url`/`robots`/`clean-url.js` 顺序、移除 `codebaby/en/*.html` 的 `canonical`）
