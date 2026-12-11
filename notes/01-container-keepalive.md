# DSH 容器保活与会话恢复机制

> 更新时间：2026-12-11。容器 `dsh-linux`。**当前状态：容器重启策略为 `unless-stopped`，另有一层宿主看门狗每分钟巡检；旧的"自动拉起已关闭"口径已失效。**

## 当前行为（2026-12-11 起）

- 容器重启策略：`unless-stopped`（2026-12-05 决策保留），即崩溃 / 退出后由 Docker 自动拉起，Docker Desktop 开机也会按策略起容器；手动 `docker stop` 后保持停止。
- 叠加宿主看门狗 `com.burkerly.dsh-keepalive`（launchd，`StartInterval=60`），脚本 `dsh-container/keepalive/dsh-keepalive.sh`，负责"假活"这一类 Docker 自己发现不了的情况：
  - Docker daemon 无响应 → 重试 3 次仍失败记"可疑"，**连续 3 轮**才升级 critical 并 `open -a Docker`；
  - 容器未运行 → `docker start`，等 20 s 复探；
  - 容器在跑但 DSH 本体无响应 → 连续 2 次才 `docker restart`，**每小时上限 3 次**后熔断；
  - sidecar / scheduler / autopilot 失败 2 次 → `launchctl kickstart -k`；router 无 launchd 托管 → 杀假活残留后 `nohup` 拉起；
  - 资源告警：swap ≥85% / 磁盘 ≤10 G 记 warn，≥95% / ≤5 G 记 critical，30 分钟节流。
- 探活口径：宿主 `https://127.0.0.1:3000/` 返回 401 视为存活。**必须用 https**——容器 3001 是 TLS+HTTP/2 代理（`dsh-web-proxy-h2.js`，解决浏览器 6 连接上限导致 SSE 占满后"点了没反应"），明文 http 一定探到 000，那是误判不是故障。
- 会话恢复脚本 `/root/.dsh/resume-session.mjs` 仍是 0 字节空文件，**没有会话级断点续跑**；看门狗只保证容器与服务活着，不负责把中断的对话接上。

## 历史规则（恢复崩溃自愈时参考）

| 退出方式 | 归类 | 守护动作（历史） |
|---|---|---|
| 面板「关闭容器」 / 密码确认停止 | 主动停止 | 不拉起（写停止标记 `stopped.flag`） |
| 崩溃 / OOM / 进程被杀等其他退出 | 意外停止 | 自动 `docker start`，就绪后恢复最新中断会话 |

- 主动 / 被动区分靠本地标记 `~/.dsh-container/stopped.flag`：标记在位则不拉起；无标记退出按意外处理。
- 会话恢复只定位「mtime 最新且含一条用户消息」的会话；找不到则不新建、直接退出。
- 恢复鉴权：读 `/root/.dsh/.launch-token`（回退 `.quick-chat-token`、`DSH_WEB_TOKEN`）换签名 Cookie，再 POST `/api/session/prompt`。

## 本地位置（Mac）

| 路径 | 作用 |
|---|---|
| `~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/keepalive/dsh-keepalive.sh` | **当前生效的看门狗主体**（`--check` 只体检不动作） |
| `~/Library/LaunchAgents/com.burkerly.dsh-keepalive.plist` | 看门狗 launchd 安装副本（60 s 一轮，RunAtLoad） |
| `~/.dsh/keepalive/keepalive.log` | 文本日志 |
| `~/.dsh/keepalive/events.jsonl` | 结构化事件流（warn / critical / info） |
| `~/.dsh/keepalive/status.json` | 最近一次体检快照 |
| `~/.dsh/keepalive/pause` | 全局暂停开关（存在即跳过） |
| `~/.dsh/keepalive/off.<service>` | 单服务停管开关 |
| `~/…/dsh-container/keepalive/keepalive.sh` | 旧守护脚本（`AUTO_START=false` 空转，已停用，仅留档） |
| `com.burkerly.dsh-container-keepalive.plist.disabled` | 旧 launchd plist（已归档） |
| `~/.dsh-container/stopped.flag` | 主动停止标记（旧机制，当前未启用） |
| `/tmp/dsh-container-keepalive.log` | 旧守护日志 |

## 常用命令

```bash
# 体检（不动作），一眼看全部服务状态
bash ~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/keepalive/dsh-keepalive.sh --check

# 看事件流
tail -f ~/.dsh/keepalive/events.jsonl

# 看门狗调度是否在
launchctl print gui/$(id -u)/com.burkerly.dsh-keepalive | grep -E "state|runs"

# 暂停 / 恢复
touch ~/.dsh/keepalive/pause && rm ~/.dsh/keepalive/pause

# 手动启动 / 停止容器
docker start dsh-linux
docker stop -t 30 dsh-linux

# 改重启策略（如需"手动停就保持停 + 开机不自启"）
docker update --restart=no dsh-linux
```

## 已知边界

- 看门狗只能救"进程 / 端口 / HTTP 层"的故障。**宿主机内存是当前最大短板**：8 GB 物理、swap 长期 90%+、Docker VM 占 3.825 GiB 而容器实占仅约 0.4 GB，降到 3 GiB 有余量；内存挤爆导致的卡顿与超时，看门狗只能记录不能根治。
- 合盖会休眠，`caffeinate` 挡不住；要合盖继续跑需接电源并 `sudo pmset -a disablesleep 1`（属系统电源策略，需用户确认）。
- 面板「关闭容器」按钮走外壳 `stopContainer()`，只 `docker stop -t 30`、不写 `stopped.flag`；在 `unless-stopped` 策略下属于"手动停止"，不会被自动拉起，行为符合预期。
- 就绪探测优先走宿主 `https://127.0.0.1:3000`；需要绕过端口映射时用 `docker exec … curl 127.0.0.1:3000`。
- 口令 / 哈希只存本地 `secrets.json`，按仓库约定不写入本公开知识库。