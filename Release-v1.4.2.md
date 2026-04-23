# Release-v1.4.2

`v1.4.2` 是一次围绕 `/admin/ai` 工作台继续收口的补丁发布：它把浏览器内 `OpenCode 终端` 正式接进 AI 工作台，同时把正式发版流程从“只推镜像”补成“版本文档 / Git tag / Docker tag / GitHub Release”一致的闭环。

## 重点变化

- `/admin/ai` 新增 `OpenCode 终端` tab，管理员可以直接在后台打开浏览器终端
- 终端直接复用现有 `server` 容器，不新增第六个核心 release 镜像
- AI overlay 启用时，项目目录会挂载到 `/workspace/vanblog`，终端 HOME 会持久化到 `./data/ai-terminal/home`
- 正式发布统一收敛到 `pnpm release:publish` / `scripts/release-publish.sh`，并补齐 `latest` 同步与远端校验

## 运维影响

- 默认主栈拓扑不变，AI 仍然是 `docker-compose.ai-qa.yml` / `docker-compose.fastgpt.yml` 按需叠加
- bundled FastGPT 固定版本矩阵不变
- 如果启用 `docker-compose.ai-qa.yml` 或 `docker-compose.latest.ai.yml`，后台 `/admin/ai` 会出现第三个 tab：`OpenCode 终端`
- 浏览器终端不自动复用 `/admin/ai` 的 provider / token；管理员首次进入后仍需自行完成 `opencode` 的 provider/login/模型配置

## 本次正式发布参数

```env
VANBLOG_DOCKER_REPO=kevinchina/deeplearning
VANBLOG_RELEASE_SUFFIX=v1.4.2-fceffa76
```

对应 Git tag / commit：

- Git tag: `v1.4.2`
- commit: `fceffa76`

## 发布镜像示例

```bash
docker compose -f docker-compose.image.yml up -d
```

如需 AI：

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

1. 打开 `/admin` 与 `/admin/ai`
2. 如果启用了 AI overlay，确认 `/admin/ai` 已出现 `OpenCode 终端` tab
3. 点击 `连接终端`，确认 `pwd` 为 `/workspace/vanblog`
4. 在终端中确认 `opencode`、`git`、`python3`、`pip`、`rg` 可用
5. 如需回滚，把 `VANBLOG_RELEASE_SUFFIX` 改回上一版，例如 `v1.4.1-<image-id>`

仓库内完整版发布说明见：[`docs/releases/v1.4.2.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.4.2.md)
