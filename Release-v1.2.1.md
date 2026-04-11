# v1.2.1 发布说明

`v1.2.1` 是围绕 **Cloudflare 缓存优先**、**稳定归档路由**、**多镜像发布可追踪** 继续推进的版本。

这版的目标不是继续增加整页实时 SSR，而是尽量让公开 HTML 更稳定，把高频变化信息拆成独立接口，减少回源和整页缓存失效。

## 这版的主要特性

- 文章正文继续保留服务端输出，兼顾 SEO
- 上一篇 / 下一篇、阅读量、访客量、评论数、相关文章、最新文章、热门文章改为独立碎片请求
- 公开接口统一补齐 CDN/Cloudflare 友好的缓存头、ETag、Last-Modified、Cache-Tag
- 增加 Cloudflare cache purge provider，便于文章和静态产物更新后做精细失效
- 增加稳定归档路由：
  - `/archive`
  - `/archive/<year>`
  - `/archive/<year>/<month>`
  - `/category/<category>/archive/<year>/<month>`
  - `/tag/<tag>/archive/<year>/<month>`
- 旧的深分页 `/page/*` 不再作为主入口，统一重定向到归档页
- 前台 `/moment` 页面文案统一显示为“动态”，后台管理仍保留“个人动态”

## 推荐镜像标签

本次发布推荐优先使用不可变 tag：

```text
v1.2.1-d53f9186
```

对应镜像：

```text
kevinchina/deeplearning:vanblog-caddy-v1.2.1-d53f9186
kevinchina/deeplearning:vanblog-server-v1.2.1-d53f9186
kevinchina/deeplearning:vanblog-website-v1.2.1-d53f9186
kevinchina/deeplearning:vanblog-admin-v1.2.1-d53f9186
kevinchina/deeplearning:vanblog-waline-v1.2.1-d53f9186
```

同时也保留版本别名和 `latest`：

```text
kevinchina/deeplearning:vanblog-caddy-v1.2.1
kevinchina/deeplearning:vanblog-server-v1.2.1
kevinchina/deeplearning:vanblog-website-v1.2.1
kevinchina/deeplearning:vanblog-admin-v1.2.1
kevinchina/deeplearning:vanblog-waline-v1.2.1
```

## docker compose 配置示例

如果你想直接固定使用本次版本，可以用下面这份最小 `docker-compose.yaml`。

```yaml
services:
  caddy:
    image: kevinchina/deeplearning:vanblog-caddy-v1.2.1-d53f9186
    restart: always
    depends_on:
      server:
        condition: service_healthy
      website:
        condition: service_healthy
      admin:
        condition: service_healthy
    environment:
      TZ: Asia/Shanghai
      EMAIL: your-email@example.com
    volumes:
      - ./log:/var/log
      - ./caddy/config:/root/.config/caddy
      - ./caddy/data:/root/.local/share/caddy
    ports:
      - "80:80"

  server:
    image: kevinchina/deeplearning:vanblog-server-v1.2.1-d53f9186
    restart: always
    init: true
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    environment:
      TZ: Asia/Shanghai
      NODE_ENV: production
      VAN_BLOG_DATABASE_URL: postgresql://postgres:postgres@postgres:5432/vanblog
      VAN_BLOG_REDIS_URL: redis://redis:6379
      VAN_BLOG_WALINE_DB: waline
      VAN_BLOG_CADDY_MANAGE_HTTPS: "false"
      VANBLOG_CADDY_API_URL: http://caddy:2019
      VANBLOG_WEBSITE_CONTROL_URL: http://website:3011
      VANBLOG_WEBSITE_ISR_BASE: http://website:3001/api/revalidate?path=
    volumes:
      - ./data/static:/app/static
      - ./log:/var/log
      - ./aliyunpan/config:/root/.config/aliyunpan
    expose:
      - "3000"
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:3000/swagger || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 30s

  website:
    image: kevinchina/deeplearning:vanblog-website-v1.2.1-d53f9186
    restart: always
    init: true
    environment:
      TZ: Asia/Shanghai
      NODE_ENV: production
      PORT: 3001
      WEBSITE_CONTROL_PORT: 3011
      VAN_BLOG_SERVER_URL: http://server:3000
      VAN_BLOG_REVALIDATE: "false"
      VAN_BLOG_ALLOW_DOMAINS: pic.mereith.com
    expose:
      - "3001"
      - "3011"
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O - http://127.0.0.1:3011/health >/dev/null || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 20s

  admin:
    image: kevinchina/deeplearning:vanblog-admin-v1.2.1-d53f9186
    restart: always
    expose:
      - "3002"
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:3002/admin/ || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 20s

  postgres:
    image: postgres:16-alpine
    restart: always
    environment:
      TZ: Asia/Shanghai
      POSTGRES_DB: vanblog
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d vanblog"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 20s

  redis:
    image: redis:7-alpine
    restart: always
    volumes:
      - ./data/redis:/data
    command: ["redis-server", "--appendonly", "yes"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 10s
```

## 启动方式

如果你使用上面的固定镜像标签配置：

```bash
docker compose up -d
```

查看状态：

```bash
docker compose ps
docker compose logs -f caddy server website admin postgres redis
```

如果你更想复用仓库内模板，推荐这样启动：

```bash
cp .env.release.example .env
# 把 VANBLOG_RELEASE_SUFFIX 改成 v1.2.1-d53f9186

docker compose -f docker-compose.image.yml pull
docker compose -f docker-compose.image.yml up -d
```

如果你要启用内置 HTTPS：

```bash
docker compose -f docker-compose.image.yml -f docker-compose.https.yml up -d
```

初始化入口：

```text
http://<你的域名或IP>/admin/init
```

## 升级提醒

- 如果你之前还在依赖旧的 `/page/*` 深分页，请同步检查是否已经切到新的归档页入口
- 如果你使用 Cloudflare，这版需要配合 dashboard 上的 Cache Rules 才能把效果发挥出来；仓库代码只负责 origin contract 和 purge
- 如果没有配置 `VAN_BLOG_CLOUDFLARE_API_TOKEN` / `VAN_BLOG_CLOUDFLARE_ZONE_ID`，站点仍可运行，但不会自动调用 Cloudflare purge
- 建议生产环境优先固定到不可变 tag，而不是只使用 `latest`

## 相关链接

- [仓库内 `docs/releases/v1.2.1.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.2.1.md)
- [Release 指南](https://github.com/xxddccaa/vanblog/blob/master/RELEASE.md)
- [Deploy 指南](https://github.com/xxddccaa/vanblog/blob/master/DEPLOY.md)
- [返回首页](Home)
