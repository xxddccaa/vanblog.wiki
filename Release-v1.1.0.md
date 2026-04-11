# v1.1.0 发布说明

`v1.1.0` 是数据库架构升级版本，主站从 MongoDB 迁移到 PostgreSQL + Redis。

## 核心变化

- 主业务数据切换到 PostgreSQL
- 缓存与任务状态切换到 Redis
- 导入恢复支持更多站点数据
- 导入恢复改为异步任务，可查看进度
- 初始化页更适合“先初始化、再导入备份”的流程

## 推荐做法

1. 使用 `docker-compose.image.yml` 部署新版本
2. 先完成初始化
3. 在后台导入从 `v1.0.3` 导出的 JSON
4. 检查文章、页面、分类、标签、动态、友链、关于页等内容
5. 确认前台访问与后台登录正常

## 迁移原则

推荐标准路径：

`v1.0.3 -> 导出 JSON -> v1.1.0 -> 导入 JSON`

不建议把旧版 MongoDB 数据目录直接拿来原地启动新版本。

## 详细文档

- [仓库内 `docs/releases/v1.1.0.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.1.0.md)
- [返回首页](Home)
- [查看 v1.0.3](Release-v1.0.3)
