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

## docker compose 文件

`v1.1.0` 推荐直接使用仓库现成文件，而不是手写一整份 compose：

- [`docker-compose.image.yml`](https://github.com/xxddccaa/vanblog/blob/master/docker-compose.image.yml)
- [`docker-compose.https.yml`](https://github.com/xxddccaa/vanblog/blob/master/docker-compose.https.yml)（按需叠加）
- [`.env.release.example`](https://github.com/xxddccaa/vanblog/blob/master/.env.release.example)

## 启动方式

先准备环境变量：

```bash
cp .env.release.example .env
```

然后按需修改 `.env` 里的：

- 端口
- 数据目录
- 数据库密码
- Redis 密码
- 邮箱和域名
- `VANBLOG_RELEASE_SUFFIX`

如果你要固定某次发布，建议使用不可变 tag，例如：

```bash
export VANBLOG_DOCKER_REPO=kevinchina/deeplearning
export VANBLOG_RELEASE_SUFFIX=v1.1.0-<image-id>
```

然后启动：

```bash
docker compose -f docker-compose.image.yml pull
docker compose -f docker-compose.image.yml up -d
```

如果你还要叠加 HTTPS 配置：

```bash
docker compose -f docker-compose.image.yml -f docker-compose.https.yml up -d
```

如果你想固定到某次已发布镜像，而不是使用移动版本别名，可以直接这样部署：

```bash
export VANBLOG_DOCKER_REPO=kevinchina/deeplearning
export VANBLOG_RELEASE_SUFFIX=v1.1.0-8beb2b32
docker compose -f docker-compose.image.yml up -d
```

这样各服务会解析为类似下面的镜像：

- `kevinchina/deeplearning:vanblog-caddy-v1.1.0-8beb2b32`
- `kevinchina/deeplearning:vanblog-server-v1.1.0-8beb2b32`
- `kevinchina/deeplearning:vanblog-website-v1.1.0-8beb2b32`
- `kevinchina/deeplearning:vanblog-admin-v1.1.0-8beb2b32`
- `kevinchina/deeplearning:vanblog-waline-v1.1.0-8beb2b32`

查看日志：

```bash
docker compose logs -f caddy server website admin postgres redis waline
```

初始化入口：

```text
http://<你的域名或IP>/admin/init
```

## 迁移原则

推荐标准路径：

`v1.0.3 -> 导出 JSON -> v1.1.0 -> 导入 JSON`

不建议把旧版 MongoDB 数据目录直接拿来原地启动新版本。

## 详细文档

- [仓库内 `docs/releases/v1.1.0.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.1.0.md)
- [返回首页](Home)
- [查看 v1.0.3](Release-v1.0.3)
