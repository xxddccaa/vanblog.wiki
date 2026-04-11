# VanBlog 发布说明

这页用来说明 `v1.0.3` 与 `v1.1.0` 两个关键版本的定位、迁移关系与推荐使用方式。

当前仓库后续统一以 `master` 作为默认维护分支，页面中的仓库文档链接也已切换到 `master`。

## 先看结论

- 如果你还在 **旧版 MongoDB 架构**，先使用 `v1.0.3`
- 在旧系统后台导出站点 JSON
- 再部署 `v1.1.0`
- 在新系统里导入 JSON 完成迁移

也就是说，推荐路径是：

`v1.0.3 -> 导出 JSON -> v1.1.0 -> 导入 JSON`

## v1.0.3 是什么

`v1.0.3` 是 **旧版 MongoDB 架构下的稳定导出桥接版本**。

它的主要作用不是长期运行，而是：

- 保持旧版博客内容可读
- 确保可以从旧系统稳定导出完整站点 JSON
- 为迁移到 `v1.1.0` 提供中转版本

适合这些场景：

- 旧博客数据还在 MongoDB 数据目录里
- 你需要一个可正常导出备份的旧版镜像
- 你准备后续迁移到 PostgreSQL + Redis 新架构

### v1.0.3 推荐做法

1. 用 `v1.0.3` 启动旧版站点
2. 打开后台 `/admin/site/setting?tab=backup`
3. 点击“导出站点 JSON”
4. 保存导出的 JSON 文件
5. 停掉旧版环境，开始部署 `v1.1.0`

## v1.1.0 是什么

`v1.1.0` 是 **数据库架构升级版本**，主站从 MongoDB 迁移到 PostgreSQL + Redis。

核心变化：

- 主业务数据切换到 PostgreSQL
- 缓存与任务状态切换到 Redis
- 导入恢复支持更多站点数据
- 导入恢复改为异步任务，可查看进度
- 初始化页更适合“先初始化、再导入备份”的流程
- 默认部署方式偏向 HTTP-only，可按需叠加 HTTPS 配置

### v1.1.0 推荐做法

1. 使用 `docker-compose.image.yml` 部署新版本
2. 先完成初始化
3. 在后台导入从 `v1.0.3` 导出的 JSON
4. 检查文章、页面、分类、标签、动态、友链、关于页等内容
5. 确认前台访问与后台登录正常

## 为什么不建议直接搬 MongoDB 数据目录

`v1.1.0` 的标准迁移路径是：

- 从旧系统导出 JSON
- 在新系统导入 JSON

不建议把旧版 MongoDB 数据目录直接拿来原地启动新版本，因为 `v1.1.0` 的目标是 **兼容导出的 JSON**，不是直接兼容旧数据库目录。

## 发布与镜像建议

镜像仓库：`kevinchina/deeplearning`

推荐优先级：

- 生产环境：使用不可变 tag，例如 `vanblog-server-v1.1.0-<image-id>`
- 人工查看：使用版本 tag，例如 `vanblog-server-v1.1.0`
- 临时体验：使用 `latest`

## 推荐迁移路线

### 旧站还在 MongoDB

直接走这条：

1. 部署 `v1.0.3`
2. 导出 JSON
3. 部署 `v1.1.0`
4. 导入 JSON

### 新部署用户

如果你不是旧站迁移，而是全新部署，直接使用 `v1.1.0` 即可。

## 仓库内完整说明

更详细的版本说明在仓库文档中：

- [`docs/releases/v1.0.3.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.0.3.md)
- [`docs/releases/v1.1.0.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.1.0.md)
- [`RELEASE.md`](https://github.com/xxddccaa/vanblog/blob/master/RELEASE.md)
- [`DEPLOY.md`](https://github.com/xxddccaa/vanblog/blob/master/DEPLOY.md)

## 一句话总结

- `v1.0.3`：旧架构导出桥接版
- `v1.1.0`：PostgreSQL + Redis 新架构正式版
- 标准迁移方式：**先导出 JSON，再导入 JSON**
