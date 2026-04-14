# v1.3.2 发布说明

`v1.3.2` 是在 `v1.3.0` 基础上继续打磨后台可用性、暗色主题适配、编辑器稳定性与发布流程的一次稳定版发布。

这版的重点不是继续堆新功能，而是把 `/admin` 在真实博客场景下的一批问题补齐，尤其是文章编辑器正文加载、浏览器缓存干扰、Safari / 公网转发访问差异，以及后台暗色主题细节。

## 这版的主要特性

- 修复后台文章编辑器在真实数据场景下“前台有文章、后台编辑器却看不到正文”的问题
- 修复编辑器本地空白缓存覆盖服务端正文的问题
- 修复 `/admin/editor` 和 `/admin/code` 参数读取在当前运行时下不稳定的问题
- 修复 `/admin/init`、`/admin/user/login`、`/admin/user/restore` 暗色主题下的信息块、卡片和背景颜色异常
- 修复暗色模式下编辑器工具栏、左侧 Markdown 编辑区、右侧预览区、状态栏、tooltip 和图标样式不一致的问题
- 调整后台静态资源缓存策略：
  - `/admin/index.html` 强制重新校验
  - 带 hash 的后台静态资源允许长期缓存
- 统一发布流程：
  - 根目录 `package.json` 版本更新到 `1.3.2`
  - Git tag 使用 `v1.3.2`
  - GitHub Actions 不再承担正式镜像发布流程
  - `RELEASE.md` 明确要求版本说明与 docker compose 配置单同步维护

## 相比 v1.3.0 的区别

如果你当前线上或对外分发仍以 `v1.3.0` 为基线，那么 `v1.3.2` 可以重点关注这些变化：

### 1. 后台编辑器可用性更稳定

`v1.3.0` 已经完成 Node 24、多镜像拆分和一批部署链路整理，但后台编辑器在真实博客内容、公网转发 origin、浏览器缓存场景下仍有一些使用门槛。

`v1.3.2` 继续补齐了这些问题：

- 编辑页与代码页不再依赖不稳定的 `history.location.query`
- 修复文章编辑页正文加载异常
- 修复空白缓存覆盖服务端内容
- 修复 Safari / 公网转发场景下正文不显示的问题

### 2. 暗色主题从“基本能用”提升到“可长期使用”

相比 `v1.3.0`，`v1.3.2` 对后台暗色模式补齐了更多细节，包括：

- 初始化页
- 登录页
- 找回密码页
- 编辑器页

这次不仅修复了白底提示块，也补齐了：

- 工具栏
- Markdown 编辑区
- 预览区
- 状态栏
- 图标 hover / active 状态
- 提示浮层背景色

### 3. 后台静态资源缓存策略更适合持续发布

`v1.3.2` 调整了后台静态资源缓存行为：

- `/admin/index.html` 不再长期缓存，避免浏览器一直吃旧壳文件
- 带 hash 的 JS / CSS / 图片等静态资源继续长期缓存

这能减少“代码已经更新，但浏览器仍然在使用旧后台资源”的问题。

### 4. 发布纪律进一步收敛到本机

`v1.3.2` 明确把正式发布流程收敛到本机：

- 先通过本机测试
- 本机构建镜像
- 本机推送 Docker Hub
- 同步写版本 wiki / release note
- 同步提供 compose 配置单

避免 push/tag 后又在 GitHub Actions 上触发额外噪音。

## 推荐镜像标签

本次发布推荐优先使用不可变 tag：

```text
v1.3.2-80ccbc94
```

对应镜像：

```text
kevinchina/deeplearning:vanblog-caddy-v1.3.2-80ccbc94
kevinchina/deeplearning:vanblog-server-v1.3.2-80ccbc94
kevinchina/deeplearning:vanblog-website-v1.3.2-80ccbc94
kevinchina/deeplearning:vanblog-admin-v1.3.2-80ccbc94
kevinchina/deeplearning:vanblog-waline-v1.3.2-80ccbc94
```

同时也保留版本别名和 `latest`：

```text
kevinchina/deeplearning:vanblog-caddy-v1.3.2
kevinchina/deeplearning:vanblog-server-v1.3.2
kevinchina/deeplearning:vanblog-website-v1.3.2
kevinchina/deeplearning:vanblog-admin-v1.3.2
kevinchina/deeplearning:vanblog-waline-v1.3.2
```

> 说明：本次实际发布为 `linux/amd64` 单架构镜像。

## docker compose 配置示例

如果你想直接固定使用本次版本，可以用下面这份最小 `docker-compose.yaml`。

```yaml
services:
  caddy:
    image: kevinchina/deeplearning:vanblog-caddy-v1.3.2-80ccbc94
    restart: always
    depends_on:
      server:
        condition: service_healthy
      website:
        condition: service_healthy
      admin:
        condition: service_healthy
      waline:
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
    image: kevinchina/deeplearning:vanblog-server-v1.3.2-80ccbc94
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
      VAN_BLOG_WALINE_DATABASE_URL: postgresql://postgres:postgres@postgres:5432/waline
      VAN_BLOG_CADDY_MANAGE_HTTPS: "false"
      VAN_BLOG_CLOUDFLARE_API_TOKEN: ""
      VAN_BLOG_CLOUDFLARE_ZONE_ID: ""
      VANBLOG_ISR_TOKEN: ""
      VANBLOG_CADDY_API_URL: http://caddy:2019
      VANBLOG_WEBSITE_CONTROL_URL: http://website:3011
      VANBLOG_WALINE_CONTROL_URL: http://waline:8361
      VANBLOG_WEBSITE_ISR_BASE: http://website:3001/api/revalidate?path=
      WALINE_JWT_TOKEN: "replace-with-a-long-random-string"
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
    image: kevinchina/deeplearning:vanblog-website-v1.3.2-80ccbc94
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
      VANBLOG_ISR_TOKEN: ""
      WALINE_JWT_TOKEN: "replace-with-a-long-random-string"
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
    image: kevinchina/deeplearning:vanblog-admin-v1.3.2-80ccbc94
    restart: always
    expose:
      - "3002"
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:3002/admin/ || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 20s

  waline:
    image: kevinchina/deeplearning:vanblog-waline-v1.3.2-80ccbc94
    restart: always
    init: true
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      TZ: Asia/Shanghai
      NODE_ENV: production
      PORT: 8360
      WALINE_CONTROL_PORT: 8361
      PG_HOST: postgres
      PG_PORT: 5432
      PG_DB: waline
      PG_USER: postgres
      PG_PASSWORD: postgres
      JWT_TOKEN: "replace-with-a-long-random-string"
    expose:
      - "8360"
      - "8361"
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O - http://127.0.0.1:8361/health >/dev/null || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 30s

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
docker compose logs -f caddy server website admin waline postgres redis
```

如果你更想复用仓库内模板，推荐这样启动：

```bash
cp .env.release.example .env
# 把 VANBLOG_RELEASE_SUFFIX 改成 v1.3.2-80ccbc94

docker compose -f docker-compose.image.yml pull
docker compose -f docker-compose.image.yml up -d
```

如果你直接用环境变量覆盖，也可以这样启动：

```bash
VANBLOG_DOCKER_REPO=kevinchina/deeplearning \
VANBLOG_RELEASE_SUFFIX=v1.3.2-80ccbc94 \
docker compose -f docker-compose.image.yml up -d
```

初始化入口：

```text
http://<你的域名或IP>/admin/init
```

## 升级提醒

- 如果你是从 `v1.3.0` 升级到 `v1.3.2`，建议重点验证 `/admin/article` 与 `/admin/editor?type=article&id=<id>` 是否能正常看到正文
- 如果你长期使用后台暗色模式，建议升级后顺手检查初始化页、登录页、找回密码页和编辑器页的视觉细节
- `/swagger` 现在通过 Caddy 公网入口默认返回 `404`，这是预期行为
- 建议生产环境优先固定到不可变 tag，而不是只使用 `latest`

## 相关链接

- [仓库内 `docs/releases/v1.3.2.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.3.2.md)
- [Release 指南](https://github.com/xxddccaa/vanblog/blob/master/RELEASE.md)
- [Deploy 指南](https://github.com/xxddccaa/vanblog/blob/master/DEPLOY.md)
- [返回首页](Home)
