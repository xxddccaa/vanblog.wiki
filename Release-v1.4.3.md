# Release-v1.4.3

`v1.4.3` 是一次偏后台体验的补丁发布，重点修掉管理员登录态过期后 `/admin/article` 等管理页容易表现成“列表空了、但不知道其实已经掉线”的问题。

## 重点变化

- 后台请求层统一识别标准 `401 Unauthorized`，不再让文章列表之类页面静默落成空状态
- 登录过期时会自动清理旧 token，直接跳回 `/admin/user/login`
- 登录页会显示一次性的 `登录已过期，请重新登录` 提示，并保留原始后台地址用于重新登录后的回跳
- 补齐登录过期跳转链路的自动化测试，避免以后又回到“只有手动登出再登录才恢复”的体验

## 运维影响

- 默认主栈拓扑不变，仍然是 `caddy`、`server`、`website`、`admin`、`waline`、`postgres`、`redis`
- AI 工作台、`OpenCode 终端` 与 bundled FastGPT 的可选部署方式都不变
- 不需要新增环境变量，也不需要调整现有 compose 编排
- 已经在使用 `v1.4.2` 的部署，可以直接升级到 `v1.4.3`

## 本次正式发布参数

```env
VANBLOG_DOCKER_REPO=kevinchina/deeplearning
VANBLOG_RELEASE_SUFFIX=v1.4.3-eb6df093
```

对应 Git tag / commit：

- Git tag: `v1.4.3`
- commit: `eb6df093`

## 发布镜像示例

```bash
docker compose -f docker-compose.image.yml up -d
```

如需只连接已有私有 FastGPT：

```bash
docker compose -f docker-compose.image.yml -f docker-compose.ai-qa.yml up -d
```

如需 bundled FastGPT：

```bash
docker compose -f docker-compose.image.yml -f docker-compose.ai-qa.yml -f docker-compose.fastgpt.yml up -d
```

如需 latest 快速体验：

```bash
docker compose -f docker-compose.latest.ai.yml up -d
```

## 升级后建议验收

1. 打开 `/admin/article` 或其他后台列表页，确认数据正常展示
2. 让管理员登录态过期后再次访问后台，确认会自动跳到登录页
3. 确认登录页出现一次性的 `登录已过期，请重新登录` 提示
4. 重新登录后，确认会回到原来的后台页面而不是丢回首页
5. 如需回滚，把 `VANBLOG_RELEASE_SUFFIX` 改回上一版，例如 `v1.4.2-<image-id>`

仓库内完整版发布说明见：[`docs/releases/v1.4.3.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.4.3.md)
