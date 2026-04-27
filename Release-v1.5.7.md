# Release-v1.5.7

`v1.5.7` 是一次围绕后台文章编辑页预览区显示问题的补丁发布，重点修掉 ByteMD 在较窄管理区宽度下预览区直接消失的问题。

## 重点变化

- 保留 ByteMD 原生 `split` 模式，不再额外接管预览渲染链路
- 当后台内容区宽度不足时，编辑区和预览区会自动改为上下堆叠，避免预览区被横向挤没
- 补齐管理端窄宽度回归检查，确保 `/admin/editor?type=article&id=...` 仍能看到预览内容

## 运维影响

- 默认主栈拓扑不变，仍然是 `caddy`、`server`、`website`、`admin`、`waline`、`postgres`、`redis`
- AI 工作台、`OpenCode 终端` 与 bundled FastGPT 的可选部署方式都不变
- 不需要新增环境变量，也不需要数据库迁移
- 已经在使用 `v1.5.6` 的部署，可以直接升级到 `v1.5.7`

## 本次正式发布参数

```env
VANBLOG_DOCKER_REPO=kevinchina/deeplearning
VANBLOG_RELEASE_SUFFIX=v1.5.7-3ecc6e54
```

对应 Git tag / commit：

- Git tag: `v1.5.7`
- commit: `3ecc6e54`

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

1. 打开 `/admin/editor?type=article&id=...`，确认后台文章编辑页仍能同时看到编辑区与预览区
2. 把后台内容宽度压窄后，确认 ByteMD 已切换成上下堆叠，而不是让预览区消失
3. 确认预览区中的 Markdown、代码块、Mermaid、数学公式仍然正常渲染
4. 切换暗色主题、刷新页面、切换编辑器后，确认预览区仍然可见
5. 如需回滚，把 `VANBLOG_RELEASE_SUFFIX` 改回上一版，例如 `v1.5.6-<image-id>`

仓库内完整版发布说明见：[`docs/releases/v1.5.7.md`](https://github.com/xxddccaa/vanblog/blob/master/docs/releases/v1.5.7.md)
