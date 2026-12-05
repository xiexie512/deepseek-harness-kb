# DSH 容器保活与会话恢复机制

> 更新时间：2026-12-05。容器 `dsh-linux`。**当前后台自动拉起已默认关闭：只有手动点「启动容器」才起，打开面板不会自动启动。**

## 当前行为（2026-12-05 起）

- 后台保活守护默认不拉起容器：`keepalive.sh` 顶部 `AUTO_START=false`，脚本直接退出；launchd 代理已 `bootout`，plist 已移出 `~/Library/LaunchAgents/` 归档。
- 容器停止后保持停止状态，不会被任何后台任务自动重启；启动只能走外壳面板按钮 / 菜单 / 离线页「启动容器」，或手动 `docker start dsh-linux`。
- 容器重启策略为 `no`，Docker Desktop 自身也不会开机拉起。
- 会话恢复脚本 `/root/.dsh/resume-session.mjs` 仍保留，但只有守护主动触发时才会跑；停用后不会自动给中断会话发「继续推进」。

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
| `~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/keepalive/` | 守护脚本源码目录 |
| `keepalive.sh` | 守护主体；顶部 `AUTO_START` 总开关，默认 `false` 空转退出 |
| `keepalive.sh.bak-autostart-20261205` | 停用前备份 |
| `com.burkerly.dsh-container-keepalive.plist.disabled` | 已归档的 launchd plist（原安装副本） |
| `~/.dsh-container/stopped.flag` | 主动停止标记（存在即不拉起，恢复自愈后生效） |
| `~/.dsh-container/keepalive.pause` | 总暂停开关（存在则守护直接退出） |
| `~/.dsh-container/secrets.json` | 停止密码哈希（仅本地，不进仓库） |
| `/tmp/dsh-container-keepalive.log` | 守护动作日志 |
| 容器内 `/root/.dsh/resume-session.mjs` | 会话恢复脚本 |

## 常用命令

```bash
# 查看当前是否还有保活调度（应为空）
launchctl list | grep dsh-container-keepalive

# 手动启动 / 停止容器（外壳按钮走的就是 docker start / docker stop -t 30）
~/.docker/bin/docker start dsh-linux
~/.docker/bin/docker stop -t 30 dsh-linux

# 恢复后台崩溃自愈（两步）：
# 1) 改 keepalive.sh 顶部 AUTO_START 为 true，或运行时带环境变量；
# 2) 把归档 plist 装回 LaunchAgents 并 bootstrap：
cp keepalive/com.burkerly.dsh-container-keepalive.plist.disabled \
   ~/Library/LaunchAgents/com.burkerly.dsh-container-keepalive.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.burkerly.dsh-container-keepalive.plist

# 密码确认停止（恢复自愈后：主动停止，守护不再拉起）
bash keepalive/stop-with-password.sh

# 重置停止密码
bash keepalive/init-password.sh
```

## 已知边界

- 官方桌面 App 为闭源二进制，面板「关闭容器」按钮的点击事件外部挂钩不到；外壳 `stopContainer()` 目前只 `docker stop -t 30`，不落 `stopped.flag`。恢复自愈后，走外壳/面板停止仍会被当成意外退出重新拉起；如需面板关闭也不拉起，需在停止路径同步写一份 `stopped.flag`（源码在 `mac-app/main.swift`，需重新打包生效）。
- 就绪探测走 `docker exec` 进容器内 `curl 127.0.0.1:3000`，不依赖宿主端口映射链路。
- 口令 / 哈希只存本地 `secrets.json`，按仓库约定不写入本公开知识库。
