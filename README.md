# 元宝搜索开发者社区

一个面向独立开发者与高校开发者的任务社区：注册 → 领取任务 → 提交材料 → 运营审核 → 积分入账 → 排行榜。

## 技术说明

- 纯前端单页应用，单文件 `index.html`，零外部依赖
- 数据存储使用 Supabase（PostgreSQL + Row Level Security）
- 所有读写经由数据库函数 `app_api` 完成，前端仅持有 publishable key（设计上公开）

## 部署

把 `index.html` 放到任意静态托管即可（GitHub Pages / Vercel / Netlify / 对象存储）。
数据不需要迁移，始终在同一个 Supabase 项目里。
