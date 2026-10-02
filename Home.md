# VanBlog Wiki

这里是当前仓库的 wiki 入口页，用来汇总发布说明、迁移路线和仓库文档索引。

当前仓库后续统一以 `master` 作为默认维护分支，下面的仓库文档链接也都统一指向 `master`。

## 快速入口

- [仓库文档索引](Docs-Index)
- [单镜像 all-in-one 部署指南](Deploy-All-In-One)
- [v1.8.8 发布说明](Release-v1.8.8)
- [v1.8.7 发布说明](Release-v1.8.7)
- [v1.8.5 发布说明](Release-v1.8.5)
- [v1.8.4 发布说明](Release-v1.8.4)
- [v1.8.2 发布说明](Release-v1.8.2)
- [v1.7.4 发布说明](Release-v1.7.4)
- [v1.7.3 发布说明](Release-v1.7.3)
- [v1.7.2 发布说明](Release-v1.7.2)
- [v1.7.1 发布说明](Release-v1.7.1)
- [v1.7.0 发布说明](Release-v1.7.0)
- [v1.6.2 发布说明](Release-v1.6.2)
- [v1.0.3 发布说明](Release-v1.0.3)
- [v1.1.0 发布说明](Release-v1.1.0)
- [v1.2.1 发布说明](Release-v1.2.1)
- [v1.3.2 发布说明](Release-v1.3.2)
- [v1.3.3 发布说明](Release-v1.3.3)
- [v1.3.5 发布说明](Release-v1.3.5)
- [v1.3.7 发布说明](Release-v1.3.7)
- [v1.3.8 发布说明](Release-v1.3.8)
- [v1.3.10 发布说明](Release-v1.3.10)
- [v1.3.11 发布说明](Release-v1.3.11)
- [v1.3.12 发布说明](Release-v1.3.12)
- [v1.4.0 发布说明](Release-v1.4.0)
- [v1.4.3 发布说明](Release-v1.4.3)
- [v1.4.2 发布说明](Release-v1.4.2)
- [v1.4.1 发布说明](Release-v1.4.1)
- [GitHub 仓库](https://github.com/xxddccaa/vanblog)

## 先看结论

- 如果你还在 **旧版 MongoDB 架构**，先使用 `v1.0.3`
- 在旧系统后台导出站点 JSON
- 再部署 `v1.1.0` 完成 PostgreSQL + Redis 迁移
- 如果你要继续优化 Cloudflare 缓存命中率和公开页稳定性，先升级到 `v1.2.1`
- 如果你正在使用后台编辑器、暗色主题或公网转发调试链路，建议至少升级到 `v1.3.2`
- 如果你遇到后台“保存成功但实际没保存”、私密文档标题修改不生效或 PG mindmap 编辑异常，建议直接升级到 `v1.3.3`
- 如果你已经切到 PostgreSQL 查询链路，并遇到后台列表卡顿、删除后状态不同步或标签刷新冲突，建议直接升级到 `v1.3.5`
- 如果你主要在暗色模式下使用 ByteMD、Markdown 主题、Mermaid 和后台管理界面，建议至少升级到 `v1.3.7`
- 如果你正在继续优化暗色阅读表现、前台卡片背景、代码块交互和手机端流畅度，建议至少升级到 `v1.3.8`
- 如果你线上遇到个别文章直接报 `This page couldn’t load`、代码块右上角工具条太重，或语言标签显示和原始 Markdown 不一致，建议直接升级到 `v1.3.9`
- 如果你正在统一后台品牌色、Mermaid 明暗双主题和 Markdown 主题缓存刷新，建议直接升级到 `v1.3.10`
- 如果你已经遇到 Mermaid 图前台不渲染、需要直接导出 Mermaid 图片，或想继续收紧代码块顶部留白，建议直接升级到 `v1.3.11`
- 如果你主要在手机浏览器里使用后台，并希望动态管理、私密文档、思维导图、文章等页面拥有统一而顺手的移动端体验，建议直接升级到 `v1.3.12`
- 如果你想在后台直接使用 AI 工作台、把博客内容同步到知识库问答链路，并按需部署 bundled FastGPT，建议至少升级到 `v1.4.0`
- 如果你已经在多博客共享同一套 FastGPT，或希望让自动创建资源按博客 UUID 隔离并支持静默迁移，建议直接升级到 `v1.4.1`
- 如果你已经接入 `/admin/ai` 工作台，并希望后台登录态过期时不再表现成“列表空了”，建议直接升级到 `v1.4.3`
- 如果你希望管理员直接在 `/admin/ai` 里打开浏览器终端，或希望正式发版统一走 `pnpm release:publish` 并自动补 `latest` 校验，建议至少升级到 `v1.4.2`
- 如果你需要一篇文章同时归入多个分类 / 专栏，并希望后台直接搜索或新建分类，建议直接升级到 `v1.6.2`
- 如果你希望改善 PostgreSQL 查询性能、前后台首屏包体、日志增量读取和镜像构建缓存，建议直接升级到 `v1.8.5`

标准迁移路径：

`v1.0.3 -> 导出 JSON -> v1.1.0 -> 导入 JSON -> v1.2.1 -> v1.3.2 -> v1.3.3 -> v1.3.5 -> v1.3.7 -> v1.3.8 -> v1.3.9 -> v1.3.10 -> v1.3.11 -> v1.3.12 -> v1.4.0 -> v1.4.1 -> v1.4.2 -> v1.4.3 -> v1.6.2 -> v1.8.5`

## 版本定位

- `v1.8.7`：Markdown 代码块样式、Headroom 生命周期、图表主题重绘与 WaveDrom 箭头修复版本
- `v1.8.5`：PostgreSQL 查询、前后台按需加载、日志增量读取与镜像构建缓存优化版本
- `v1.8.4`：Vanblog Plain 经典主题、暗色预览文字与首页卡片留白修复版本
- `v1.8.2`：首页 Markdown 列表预览缩进与表格内容宽度居中补丁版本
- `v1.0.3`：旧版 MongoDB 架构下的稳定导出桥接版本
- `v1.1.0`：PostgreSQL + Redis 新架构版本
- `v1.2.1`：Cloudflare 缓存优先优化与稳定归档路由版本
- `v1.3.2`：后台编辑器稳定性、暗色主题补齐与发布流程收敛版本
- `v1.3.3`：后台保存链路、私密文档信息修改与 PG mindmap 修复版本
- `v1.3.5`：PG 数据一致性修复与后台列表轻量化版本
- `v1.3.7`：Markdown 主题统一、后台独立 favicon 与代码块 / Mermaid 体验收口版本
- `v1.3.8`：暗色主题视觉重构、前台卡片背景可配置与移动端阅读体验修复版本
- `v1.3.9`：前台文章稳定性、代码块工具条轻量化与语言标签原样显示版本
- `v1.3.10`：后台主题可定制、Mermaid 明暗双主题与 Markdown 主题缓存收敛版本
- `v1.3.11`：Mermaid 导出工具、前台 Mermaid 渲染兜底与代码块间距收口版本
- `v1.3.12`：后台手机端统一壳层、移动管理卡片化与页面协调感收口版本
- `v1.4.0`：AI 工作台、可选 FastGPT 部署、双轨部署文档与发布基线版本
- `v1.4.3`：后台登录过期自动跳转、登录页回跳恢复与管理页空列表误判修复版本
- `v1.4.2`：/admin/ai 浏览器终端、server 终端宿主复用与正式发版闭环版本
- `v1.4.1`：共享 FastGPT 多博客身份隔离、自动资源迁移与 AI 工作台补丁版本
- `v1.6.2`：文章多分类 / 专栏、后台分类搜索新建、PostgreSQL categories 兼容迁移与 all-in-one 发布版本

## 推荐阅读顺序

1. 先看 [v1.8.7 发布说明](Release-v1.8.7)
2. 再看 [v1.0.3 发布说明](Release-v1.0.3)
3. 再看 [v1.1.0 发布说明](Release-v1.1.0)
4. 再看 [v1.2.1 发布说明](Release-v1.2.1)
5. 再看 [v1.3.2 发布说明](Release-v1.3.2)
6. 再看 [v1.3.3 发布说明](Release-v1.3.3)
7. 再看 [v1.3.5 发布说明](Release-v1.3.5)
8. 再看 [v1.3.7 发布说明](Release-v1.3.7)
9. 再看 [v1.3.8 发布说明](Release-v1.3.8)
10. 再看 [v1.3.9 发布说明](Release-v1.3.9)
11. 再看 [v1.3.10 发布说明](Release-v1.3.10)
12. 再看 [v1.3.11 发布说明](Release-v1.3.11)
13. 再看 [v1.3.12 发布说明](Release-v1.3.12)
14. 再看 [v1.4.0 发布说明](Release-v1.4.0)
15. 再看 [v1.4.1 发布说明](Release-v1.4.1)
16. 再看 [v1.4.2 发布说明](Release-v1.4.2)
17. 再看 [v1.4.3 发布说明](Release-v1.4.3)
18. 最后结合 [仓库文档索引](Docs-Index) 中的 `RELEASE.md`、`DEPLOY.md` 与 `docs/ai-qa-fastgpt.md`

## 仓库内完整文档

- [`README.md`](https://github.com/xxddccaa/vanblog/blob/master/README.md)
- [`RELEASE.md`](https://github.com/xxddccaa/vanblog/blob/master/RELEASE.md)
- [`DEPLOY.md`](https://github.com/xxddccaa/vanblog/blob/master/DEPLOY.md)
- [`docs/releases/README.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/README.md)
