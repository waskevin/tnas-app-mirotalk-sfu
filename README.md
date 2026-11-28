# MiroTalk SFU for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://sfu.mirotalk.com
- Docker 镜像：`mirotalk/sfu:latest`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

官方 Compose 使用 3010 Web 端口及 40000-40100 WebRTC 媒体端口，并通过配置文件和 `.env` 注入运行参数。本 TOS 包将 Web 端口映射到 10048，媒体端口缩小为 40000-40020；配置文件只读挂载，密钥不写入仓库。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
