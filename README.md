# reference-website — BGSS 原 WordPress 官网归档

本仓库是 [www.bgssai.com](https://www.bgssai.com) 原 WordPress/Elementor 官网的迁移参考归档，供 `bgssai-website` 重建时对照内容与素材。

> 不作为生产部署源。新官网实现见私有仓库 `bgssai-website`。

## 目录结构

```
content/
  pages/          # WP REST 导出的全部页面 JSON（含 HTML 正文）
  posts/          # WP REST 导出的全部文章 JSON
  media/
    media-index.json   # 媒体库索引
    files/             # 关键图片 / 资料包（中文文件名已改为 ASCII 安全名）
mirror/           # 各公开页与新闻文章的渲染 HTML 快照
```

## 原站页面清单

| 路由 | 标题 |
| --- | --- |
| `/` | 主页 |
| `/solutions/` | 解决方案 |
| `/services/` | 产品服务 |
| `/geo-ai-seo/` | GEO优化(AI SEO) |
| `/influencer-marketing/` | 网红营销 |
| `/partners/` | 渠道合作 |
| `/news/` | 新闻中心 |
| `/about-us/` | 关于我们 |
| `/contact-us/` | 联系我们 |
| `/privacy-policy/` | 隐私政策 |
| `/terms-of-service/` | 服务条款 |
| `/global-marketing-calendar/` | 国际营销日历 |

新闻文章 5 篇见 `content/posts/index.json`。

## 归档方式

通过 WordPress REST API（`/wp-json/wp/v2/*`）与公开 URL 抓取，抓取时间见 git 提交。
