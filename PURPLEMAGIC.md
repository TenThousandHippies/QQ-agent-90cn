# PurpleMagic / DNF90 QQ Agent 适配说明

这是基于 QQ Agent 0.4 的本机修改版，保留原项目扩展人设、插件、skills 与无头运行改动。

## 与 PurpleMagic 的关系

QQ Agent 不修改 ServerS5A3 游戏服务端源码。它通过 PurpleMagic 网关的 QQ 绑定 HTTP 接口工作：

- endpoint: `http://127.0.0.1:8782`
- token: 由 `ops-setup-qq-binding.sh` 生成/复用

`ops-setup-qq-binding.sh --mode b` 会复制
`integrations/qq-agent/plugins/purplemagic-binding` 并执行
`install_adapter.py`。

## 适配器兼容

本仓库 `src/app.js` 已加入两个 PurpleMagic 适配器占位：

```js
let obPortPollTimer = null;
if (obPortPollTimer) clearInterval(obPortPollTimer);
```

它们不改变运行行为，只让官方适配器的旧锚点匹配。仓库不要删除这两行，
否则 `install_adapter.py` 会在 moderation 锚点处报错。

## 无头服务器

```sh
npm install --omit=dev
npm run server
```

不要在没有桌面的 Linux 服务器使用 Electron 的 `npm start`。`qq-agent-runtime/`
提供了 Chromium + Xvfb 的 Docker 运行环境。

### Docker

```sh
docker build -f qq-agent-runtime/Dockerfile -t qq-agent-90cn:local .
docker run -d --name qq-agent --restart unless-stopped \
  -p 127.0.0.1:3210:3210 \
  -v /srv/dnf/qq-agent/data:/app/data \
  qq-agent-90cn:local
```

镜像内已设置 `QQ_AGENT_HOST=0.0.0.0`。如果确实要让局域网/公网访问
3210，把端口映射改成 `-p 3210:3210`，但必须先加反向代理认证或
防火墙白名单；不要裸奔控制台。

## 上传前

确认 `persona*.md`、`skills/` 和 `plugins/` 内容适合公开；`data/`、`node_modules/`
和含 API Key 的配置不要提交。建议先建私有仓库。