# 项目规则（dev-ce-sdd 沉淀）
> 写 spec、实现、审查时都会读这份文件。违反任何一条按 Important 处理。保持精简，越多越没人读。

## SEO 与站点结构
- R-0da5 单路径双语页面（含 `?lang=` 切换）禁止在 HTML `hreflang` 或 `sitemap.xml` `<xhtml:link>` 中声明 `?lang=` 变体，页面与 `sitemap.xml` 仅保留无参自洽 `canonical` / `og:url` / `<loc>`，`noindex` 跳转存根页禁止声明 `canonical`。来源：solutions/seo/2026-12-24-single-url-bilingual-canonical.md · 2026-12-24
- R-7b0c 可索引页面必须包含与 `canonical` 一致的 `og:url` 和 `<meta name="robots">`，且 `/assets/clean-url.js` 必须放在 `<link rel="canonical">` 之后；新增子站或页面必须同步更新对应 `sitemap.xml` 与根目录 `robots.txt`。来源：solutions/seo/2026-12-24-single-url-bilingual-canonical.md · 2026-12-24
