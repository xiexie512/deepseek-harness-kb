# DSH 容器保活与会话恢复机制

> 更新时间：2026-12-05。守护以 Mac 侧 launchd 定时轮询实现，容器 `dsh-linux`。

## 行为规则

| 退出方式 | 归类 | 守护动作 |
|---|---|---|
| 面板「关闭容器」 | 主动停止 | 不拉起（写停止标记） |
| 密码确认停止 | 主动停止 | 不拉起（写停止标记） |
| 崩溃 / OOM / 进程被杀等其他退出 | 意外停止 | 自动 `docker start`，后端就绪后给最新中断会话发送「继续推进未完成任务」 |

- 主动 / 被动的区分靠本地停止标记 `~/.dsh-container/stopped.flag`：标记在位则不拉起；无标记退出一律按意外处理。
- 会话恢复只定位「mtime 最新且含一条用户消息」的会话；找不到合格会话则不新建、直接退出。
- 恢复动作复用 quick-chat 鉴权：读取 `/root/.dsh/.launch-token`（回退 `.quick-chat-token`、环境变量 `DSH_WEB_TOKEN`）换签名 Cookie，再 POST `/api/session/prompt`。

## 本地位置（Mac）

| 路径 | 作用 |
|---|---|
| `~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/keepalive/` | 守护脚本源码目录 |
| `~/Library/LaunchAgents/com.burkerly.dsh-container-keepalive.plist` | launchd 代理（Label `com.burkerly.dsh-container-keepalive`，30s 轮询，RunAtLoad） |
| `~/.dsh-container/stopped.flag` | 主动停止标记（存在即不拉起） |
| `~/.dsh-container/keepalive.pause` | 总暂停开关（存在则守护直接退出） |
| `~/.dsh-container/secrets.json` | 停止密码哈希（仅本地，不进仓库） |
| `/tmp/dsh-container-keepalive.log` | 守护动作日志 |
| `/tmp/dsh-container-keepalive.launch.{out,err}` | launchd stdout / stderr |
| 容器内 `/root/.dsh/resume-session.mjs` | 会话恢复脚本 |

## 常用命令

```bash
# 密码确认停止（主动停止，守护不再拉起）
bash ~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/keepalive/stop-with-password.sh

# 解除主动停止、恢复保活（下次意外退出仍会拉起）
bash ~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/keepalive/resume-keepalive.sh

# 临时整守护暂停（创建 keepalive.pause）；删除该文件即恢复
touch ~/.dsh-container/keepalive.pause

# 重置停止密码（交互两遍输入，或作为参数传入）
bash ~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/keepalive/init-password.sh

# 重载 launchd 代理
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.burkerly.dsh-container-keepalive.plist
```

## 已知边界

- 官方桌面 App 为闭源二进制，面板「关闭容器」按钮的点击事件外部脚本挂钩不到；当前停止标记由我们自己的密码停止路径写入。若面板底层走 `docker stop` 且不写标记，守护会按意外退出重新拉起——如需面板关闭也完全不拉起，需在面板关闭时同步落一份 `stopped.flag`（待面板侧确认底层行为后补挂钩）。
- 就绪探测走 `docker exec` 进容器内 `curl 127.0.0.1:3000`，不依赖宿主端口映射链路。
- 口令/哈希只存本地 `secrets.json`，按仓库约定不写入本公开知识库。
