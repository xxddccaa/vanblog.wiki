# v1.0.3 发布说明

`v1.0.3` 是旧版 MongoDB 架构下的稳定导出桥接版本。

## 用途

- 保持旧版博客内容可读
- 确保旧系统可以稳定导出完整站点 JSON
- 为迁移到 `v1.1.0` 提供中转版本

## 推荐做法

1. 用 `v1.0.3` 启动旧版站点
2. 访问后台 `/admin/site/setting?tab=backup`
3. 点击“导出站点 JSON”
4. 保存导出的 JSON 文件
5. 再部署 `v1.1.0`，导入这份 JSON

## 适用场景

- 旧博客数据仍在 MongoDB 数据目录中
- 你需要一个可正常导出备份的旧版镜像
- 你准备后续迁移到 PostgreSQL + Redis 新架构

## 详细文档

- [仓库内 `docs/releases/v1.0.3.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.0.3.md)
- [返回首页](Home)
- [查看 v1.1.0](Release-v1.1.0)
