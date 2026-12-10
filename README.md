# Megastructure · 计算机科学知识地图

归藏（Swiss International Style）风格的个人网站与演示文稿。单一入口，没有散落的子页面。

**在线**：<https://megastructure0.github.io/megastructure-site/>

## 结构

```
index.html              个人网站，单页，IKB 封面第一屏 + 15 节内容 + 目录 + 站内搜索
404.html                自定义 404
sitemap.xml             站点地图
robots.txt              爬虫声明
assets/og-image.jpg     分享图 1200×630（og:image / twitter:image）
assets/hero.png         原始主视觉，已不被页面引用，留作再裁切来源
assets/favicon.svg      站点图标
assets/fonts/           自托管字体：fonts.css（Inter / Noto Sans SC / JetBrains Mono）
                        + 字体切换用的 fonts-dm-sans.css、fonts-space-grotesk.css
deck/index.html         9 页演示文稿（内嵌在网站第 13 节，滚动接近时才加载）
deck/assets/motion.min.js  离线动画兜底
```

全站无外部请求：字体自托管，图标为内联 SVG，不依赖任何 CDN。
内嵌演示文稿用 `loading="lazy"` 延迟加载，首屏因此少拉约 1.2 MB。

## 设计约束

| 项 | 值 |
|---|---|
| 强调色 | IKB `#002FA7`，全站唯一 |
| 纸白 / 墨色 | `#fafaf8` / `#0a0a0a` |
| 字体 | Inter + Noto Sans SC + JetBrains Mono，全站无衬线 |
| 形状 | 无圆角、无阴影、无渐变；1px 发丝线 + 2px 章节线 |
| 版式 | 顶部标题一律左对齐；章节为居中阅读栏 + 等宽侧栏的三列网格 |

## 演示文稿

9 页，版式全部取自锁定表：`SWISS-COVER-ASCII / S03 / S04 / S09 / S05 / S16 / S08 / S11 / SWISS-CLOSING-ASCII`。

方向键翻页，按 `P` 进入演讲者模式，每页带备注。

## 部署

GitHub Pages，来源为 `main` 分支根目录。`.nojekyll` 关闭 Jekyll 处理，仓库内容原样发布。
