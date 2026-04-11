# VanBlog Wiki

这里是当前仓库的 wiki 入口页，用来汇总发布说明、迁移路线和仓库文档索引。

当前仓库后续统一以 `master` 作为默认维护分支，下面的仓库文档链接也都统一指向 `master`。

## 快速入口

- [仓库文档索引](Docs-Index)
- [v1.0.3 发布说明](Release-v1.0.3)
- [v1.1.0 发布说明](Release-v1.1.0)
- [GitHub 仓库](https://github.com/xxddccaa/vanblog)

## 先看结论

- 如果你还在 **旧版 MongoDB 架构**，先使用 `v1.0.3`
- 在旧系统后台导出站点 JSON
- 再部署 `v1.1.0`
- 在新系统里导入 JSON 完成迁移

标准迁移路径：

`v1.0.3 -> 导出 JSON -> v1.1.0 -> 导入 JSON`

## 版本定位

- `v1.0.3`：旧版 MongoDB 架构下的稳定导出桥接版本
- `v1.1.0`：PostgreSQL + Redis 新架构版本

## 推荐阅读顺序

1. 先看 [v1.0.3 发布说明](Release-v1.0.3)
2. 再看 [v1.1.0 发布说明](Release-v1.1.0)
3. 最后结合 [仓库文档索引](Docs-Index) 中的 `RELEASE.md` 与 `DEPLOY.md`

## 仓库内完整文档

- [`README.md`](https://github.com/xxddccaa/vanblog/blob/master/README.md)
- [`RELEASE.md`](https://github.com/xxddccaa/vanblog/blob/master/RELEASE.md)
- [`DEPLOY.md`](https://github.com/xxddccaa/vanblog/blob/master/DEPLOY.md)
- [`docs/releases/README.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/README.md)
