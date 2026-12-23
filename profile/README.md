# Lycosthenes

> **长视频直播回放的游戏时间轴导览与众包索引平台**

命名取自 16 世纪目录与百科汇编先驱 **Conrad Lycosthenes (1518–1561)**——为数小时的漫长直播录像编织清晰章节目录，让观众轻点即达想看的每一段游戏时光。

## 生态仓库导航

| 仓库 | 说明 |
| :--- | :--- |
| [**`Lycosthenes/lycosthenes`**](https://github.com/Lycosthenes/lycosthenes) | 核心主仓（Go 后端 + Vue 3 前端 + 多架构 Docker 镜像 `ghcr.io/lycosthenes/lycosthenes`） |
| [**`Lycosthenes/lycosthenes.github.io`**](https://github.com/Lycosthenes/lycosthenes.github.io) | 官方门户与开源文档站（<https://lycosthenes.github.io>） |
| [**`Lycosthenes/userscript`**](https://github.com/Lycosthenes/userscript) | 播放器伴侣油猴脚本（支持在 B 站播放器直接渲染彩色游戏分段进度条与快捷打标，[GreasyFork 一键安装](https://greasyfork.org/zh-CN/scripts/612554)） |

## 30 秒 Docker 启动

```bash
git clone https://github.com/Lycosthenes/lycosthenes.git
cd lycosthenes
cp .env.example .env
docker compose up -d
```

- 观众前台：`http://localhost:31629`
- 站长后台（仅限本机访问）：`http://127.0.0.1:31630/admin`
