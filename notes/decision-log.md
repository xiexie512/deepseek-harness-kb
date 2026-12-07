# 决策与偏好记录

> 来源：由 ask-before-start 技能在开工前问答后追加。只记录会复用的稳定偏好、硬约束与被否决的方案。

## 2026-11-09 17:59 · 开工前确认闸门（ask-before-start）

- 顺序固定为「查知识库 → 建缺口清单 → 决策门 → 回写」，不跳步
- 只在会改变范围/核心方案/交付形态/验收标准/数据来源时才提问；工具与文件名之类自行决定
- 提问一次性用 interaction_ask，1–4 个问题，2–4 个选项，选项写「用户怎么回答」并说明影响
- 两轮问答后仍不确定就按推荐假设开工，并在开场句说明假设
- 只把稳定偏好、硬约束、被否决方案写回 notes/decision-log.md，一次性细节不写
- 否决：开工前先做探索性实现去猜用户意图

## 2026-11-09 18:05 · 知识库写入通道

- github.com:443 在本机不通，raw.githubusercontent.com 与 api.github.com 可达
- 因此写入必须支持 gh api 兜底，不能只依赖 git push

## 2026-11-09 18:15 · 提问形式偏好

- 开工前的确认必须弹出可点击的选项卡片（interaction_ask），用户点按钮作答
- 每个选项需 option_id/label/description 三件套齐全，label 写「用户怎么回答」而非操作措辞
- 禁止在正文用 Markdown 列表列选项让用户回「选 A 还是 B」
- 只有必须由用户提供文件/链接时才用自由输入题

## 2026-11-09 18:16 · Skill 部署范围与提问严格度

- 部署：ask-before-start 同步到 ~/.dsh/skills/ask-before-start，供容器版 DSH 使用
- 严格度：宁可多问一次 —— 只要答案会改变范围/交付形态/验收标准，即便方向已给也要先弹卡片

## 2026-11-09 19:33 · 工作台终端与文件改用自带，并接入 Git

- 决策：右侧工作台的文件树与终端一律用 DSH 自带（ui-sidebar-files / ui-sidebar-terminal）
- 停用：better-sidebar、vscode-workbench、自写 side-workbench 三者全部 disabled（disabled 计数 13→15）
- 未做的事：不自写 side-workbench 的替代实现——它那 2200 行文件/终端逻辑是按 macOS 路径写的，改用自带面板而不是改造它
- Git 落地：新建 /root/work 并 git init（首个提交 7d124d2）；ui-git-graph 行显式 disabled: false，其 /git/* 节点路由已挂载（GET /git/repos 返回 405）
- 遗留：git 图谱 UI 需先把 /root/work 添加为工作区才会显示分支/提交图

## 2026-11-09 20:36 · 自写工作台改为复用自带文件树与终端，新增 Git 页签

- 结论：dsh-side-workbench 保留外壳，文件与终端不再自实现，改为 ctx.sidebarRight 委托
- 客户端：inject=["sidebarRight"]；openTab("file"|"terminal") 先委托，失败才回落旧实现
  · 文件 → openResource("dsh-resource://file/<绝对路径>")
  · 终端 → openTab("terminal", {params:{shellPath:"/bin/bash"}})
- 宿主：新增 /api/dsh-side-workbench/git/{status,log,diff,commit}，cwd 取 DSH_WORKBENCH_GIT_ROOT（默认 /root/work）
- 部署要点：/opt/local-plugins 是镜像内拷贝而非 bind mount，改完必须 docker cp 进容器再 restart
- 实测：右侧栏出现自带 bash 与 文件 两个页签；Git 页签读到 master / 7d124d2 / 干净
- 坑：容器重启后到 401 需要 40–60 秒，早测会误判 502

<<<<<<< HEAD
## 2026-12-05 18:30 · 面板定时任务功能（dsh-scheduler + dsh-task-scheduler）

- 架构（不改 dsh 本体）：调度器是 Mac 宿主独立常驻守护，launchd KeepAlive，端口 8802；容器内只挂一个面板插件 `dsh-task-scheduler`，前端表单 + 会话下拉走容器内 RPC，任务 CRUD/试跑透传到宿主调度器。
- 调度行为：触发方式=定点时刻 / 相对延迟；到点前 `advanceMinutes`（默认 3）分钟 `docker start` 提前拉起；到点后按 `pollIntervalSec`（默认 30s）轮询后端就绪（200/303/401 算在线），就绪后经容器内现成桥 `/root/.dsh/dsh-quick-chat.mjs send <sid> <text>` 发提示词；30 分钟未就绪标 failed。本轮仅单次执行，`repeat` 字段预留 daily/weekly 未实现。
- 数据与鉴权：任务持久化 `~/.dsh/scheduler/tasks.json`，token `~/.dsh/scheduler/token`（API 头 `x-dsh-token`）；容器 env 注入 `DSH_SCHEDULER_URL=http://host.docker.internal:8802`、`DSH_SCHEDULER_TOKEN`。
- 宿主源码：`~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/scheduler/`（server.js / store.js / docker-bridge.js）；插件源码同目录 `plugins/local-plugins/dsh-task-scheduler/`。
- 已修致命坑：`@dely0/dsh-personal-workbench` 的 `lib/api/gamehubRoute.js` `ensureStandalone()` 用 `spawn('/usr/local/bin/dsh-workbench-start')` 但只包了同步 try/catch、没监听子进程 `error` 事件；镜像里该启动器不存在，ENOENT 经异步 error 事件抛成 uncaught exception，dsh 主进程 fatal、容器 restarting 循环。修法：`const _wb=spawn(...); _wb.on('error',()=>{}); _wb.unref();`。
- 遗留（未根治）：`/opt/local-plugins` 是镜像内可写层，`docker compose up -d`（recreate）会清掉后加的 link 插件源码（bili-watch / craft-anything / eac-plugin-suite / process-monitor / task-scheduler / preflight-context），node_modules 软链留在持久卷里指向空目录导致 bundle 解析失败。根治方向：compose 把这几个后加插件子目录 bind mount 到 Mac 归档 `plugins/local-plugins/`；基础插件在镜像层 recreate 不丢。
- 面板访问必须走 HTTPS：宿主 `https://127.0.0.1:3000`（h2 自签证书转发容器 3001→3000），用 http 会 ERR_EMPTY_RESPONSE。
- 前端卡片落点：侧边栏「插件」→ 找到 dsh-task-scheduler →「查看」进入插件详情，配置卡片在详情页内（slot `plugins.bundle.config` / `plugins.row.config`，与 process-monitor 同范式）。

## 2026-12-05 19:05 · 多模态输入输出补齐（看图 / 生图 / 音频输入）

- 背景：free provider 原只列纯文本模型；输出侧本地 SD1.5 后端未常驻，容器内也没有文生视频 / TTS 插件。
- 输入·图片：free provider 追加 3 个视觉模型，`input: [text, image]`：`nemotron-3.5-super-vl`、`doubao-seed-1-6-vision-250815`、`internvl3.5-latest`；带图 chat/completions 实测 200，能正确识别图中物体与颜色。注意网关可能把响应 `model` 字段改写成聚合模型名，以图理解成功（prompt_tokens 含图、描述准确）为准。
- 输出·图片：`dsh-image-gen` 走 openai-compat 双通道——`free-seedream`（freellmapi 中转，模型固定 `auto`；指定具体 seedream id 会 400）+ `local-sd15` 备选；凭据 ref 复用 FREE_API_KEY。`/images/generations` 实测 200 返回 b64_json。
- 输入·音频：语音走本地 SenseVoice ONNX 转文字（对话模型本身不收音频模态）。bundle 为 `@deepseek-ai/dsh-experimental-voice-input-bundle`，四个子条目短 id：`speech-to-text` / `speech-to-text-sensevoice` / `api-speech-to-text` / `ui-voice-input`；bundle 自带 config（`defaultProvider: sensevoice-local`、`dataRoot`）。
  - 坑 1：profile patch 必须用 bundle 短 id 覆盖；用完整包名 id 会与 bundle 重复注册 `speechToText` 服务。
  - 坑 2：`speech-to-text` 缺必填 `defaultProvider` 会 `ValidationError: invalid config`，插件不激活。
  - 原生 `sherpa-onnx-linux-arm64` addon 已装可加载；INT8 权重约 239MB，首次准备时从 HF / hf-mirror 下载并校验 SHA-256，缓存完好后重启不重下。
- 输入·视频理解：`dsh-video-lens`（抽帧 + VLM + 可选 ASR 转写）已在列；`dsh-ffmpeg` 做本地裁切 / 转码 / 抽帧等处理。
- 遗留（本轮未做）：文生视频（seedance 系列）与语音合成 / TTS 在容器内无对应 DSH 插件，freellmapi 虽有 ready 模型但缺专属接入；本地 SD1.5 后端 8000 端口未常驻，仅作备选通道。
- 配置落点：容器 `/root/.dsh/profiles/web/cordis.patch.yml`（改前备份 `.bak-multimodal-*` / `.bak-voice*`）；凭据 `/root/.dsh/.credentials.yaml`（新增 image-gen free-seedream ref）。

## 2026-12-05 19:30 · 定时任务入口缺失排查修复 + 面板自动拉起容器归因

- 问题一（面板看不到定时任务）根因：DSH 启动只激活 `package.json` 里 `dsh.profile.bundles` 列出的 bundle；该清单被精简到只剩 6 个官方 bundle，17 个 link 本地插件里 16 个被移出（task-scheduler / process-monitor / bili-watch / kb-panel 等）。后端不 `apply`、面板路由实测 404；前端插件列表仍按 dependencies 元数据显示卡片，但挂不出操作界面。Node 模块解析、软链、package.json 元数据均正常，排除这些。
- 修复一：把 dependencies 中所有 `link:` 包名全量补回 `dsh.profile.bundles`（6→22），`/root/.dsh/profiles/web/package.json` 与 `/root/.dsh/dsh-plugin-control-clean.json` 两份同步；改前备份 `.bak-bundles-*`。`dsh-preflight-context` 源码在可写层丢失（软链指向空目录），从 Mac 归档 `plugins/local-plugins/dsh-preflight-context/` `docker cp` 回 `/opt/local-plugins/`。
- 问题一次生坑（403 空态）：两个本地面板插件 `panel.js` 的 `allowed()` 做 Origin 协议/端口全等比对；外部面板经 h2 代理是 `https://127.0.0.1:3000`，后端 webServer 自报 origin 为 http，代理改写后被误判跨站返回 403，前端拉不到 tasks/sessions 显示空态。修法：remoteAddress 为 loopback 且 Host 为 loopback 即放行（回环本身无跨站风险），不再强制 Origin 协议/端口全等；`dsh-task-scheduler` 与 `dsh-process-monitor` 的 `panel.js` 同步改，Mac 归档与容器内一致（备份 `.bak-origin-*`）。
- 修复后实测：两插件 `apply` 成功、面板路由带浏览器 Origin 头均 200；详情页定时任务卡片、新建任务按钮、历史任务（状态/试跑/删除）正常显示。宿主调度器 8802 监听正常、容器内可达，401 为 token 校验非超时。
- 问题二（打开面板容器仍被拉起）归因：后台保活守护确已关闭——`keepalive.sh` `AUTO_START=false`、launchd 无保活任务、plist 已归档；悬浮球只探活不 `docker start`。残留自动拉起来自 Docker 重启策略实测 `unless-stopped`：非手动 stop 的退出会被 daemon 自动重启，Docker Desktop 开机也按策略拉起。
- 口径决策：本轮用户选择**保留 `unless-stopped`**（崩溃/退出后自动自愈重启），未改策略。注意这与 `01-container-keepalive.md` 第 9 行"重启策略为 no"的既有口径存在漂移，文档待对齐；若日后要"手动停止后保持停止、开机不自启"，执行 `docker update --restart=no dsh-linux`。
- 遗留：历史一条 failed 任务 lastError 为"缺少启动令牌 DSH_WEB_TOKEN（web runtime 未就绪）"，属当时执行时序问题，与本次入口缺失无关；`dsh-integrated-hub` 仍为历史已知缺包未激活。

## 2026-12-05 20:05 · 路由器模态自动分池 + our-free-model catalog 并入 FreeLLMAPI 统一路由池

- 链路：DSH → smart-router（宿主 31416）→ FreeLLMAPI（127.0.0.1:31415）。本轮在路由器层做两件事：多模态自动选模型、把 DSH 插件 `our-free-model` 提供的模型并入统一路由池，凭据统一走 FREE_API_KEY 经 31415 上游。
- 模态分池（smart-router.js）：`detectModalities` 扫描 messages 的 image/audio/video part；带多模态输入时先按 `supportsVision` 分池——判定优先级为 catalog 显式标注 > 本地 model-caps.json > id 正则（vl/vision/omni/image）。视觉候选非空则只排视觉池；视觉池为空时 `degradeMultimodal` 把非文本 part 降级为文本占位（保留已有 caption/transcript/text，路由器本身不做 OCR/ASR/抽帧），退回纯文本池。带模态请求绕开纯文本 `PIN_AUTO`（nemotron-3-ultra-550b）钉选。决策日志事件：`modality_route` / `modality_degrade`，`prepared` 记录 `modality` 与 `degraded`。
- catalog 并入：our-free-model 的 kiloRows 共 14 条；实测上游 31415 已把 kilo 通道模型以 `kilo-` 前缀重新收录，但不带模态与上下文窗口标注（多数 ctx 为空）。归一化匹配有噪声，映射表手工锁定 8 条 `catalog id → 上游 kilo- id`；其余 6 条上游无对应实体，经 FreeLLMAPI 无法调用，排除出池。映射/能力快照落在 `~/.dsh/mac-sidecar/our-free-catalog.json`（含 vision/ctx/name/channel）。
- 路由器回填与暴露：启动读 catalog 快照，把 vision/ctx 回填到对应上游实体（上游 ctx 缺失时用 catalog 兜底）；`GET /v1/models` 透传时注入 8 条别名条目（`owned_by=our-free-model`、`router_alias` 指向上游真实 id、available 跟随上游目标）。请求写 catalog 别名时路由器在转发前映射回上游 id。
- 实测：纯文本 auto 200（PIN_AUTO 钉 ultra，modality 全 false、未降级）；别名 `kilo-auto/free` 端到端 200，回显 `kilo-auto/free`；带图请求进入视觉池（visionPool=7 / textPool=19）；降级函数离线单测通过（图片/音频占位正确、caption/transcript 保留）。其余 kilo 视觉/大模型当时返回 502/429，属免费通道抖动，由路由器现有健康度打分 + 502 换模型 + 429 冷却重试兜底。
- 改动文件：宿主 `~/Doubao/chats/2026-11-06/new-chat-3/dsh-container/mac-sidecar/smart-router.js`（备份 `.bak-catalog-*` / `.bak-modal-*`）；新增 `~/.dsh/mac-sidecar/our-free-catalog.json`。路由器由 launchd `com.burkerly.dsh-llm-router.plist` KeepAlive 守护，改后杀进程自动加载新代码。
- 遗留：① 6 条上游无实体的 catalog 模型（tinsel-alpha / flint-v1.1 / toolcall / ernie-5.5-flash / lfm3-1.7b / particle-1）未接入；② 视觉模型端到端真实发图识别需等免费通道恢复后复核；③ catalog 快照为静态生成，上游 kilo- 清单或 catalog 变化后需重新生成 `our-free-catalog.json`；④ 上游 /v1/models 本身不带模态字段，视觉能力仍依赖本地 catalog/model-caps 标注回填。
=======
## 2026-11-10 18:39 · DCC 连接器（达芬奇 / Blender）

- 路线：达芬奇选 Studio 版的原生外部脚本 API，与 Blender 共用同一个 MCP 服务；否决「GUI 截图+点击」与「免费版 Console 手动粘贴」两条路线
- 现实约束：本机 DaVinci Resolve 21.1.1 为免费版，scriptapp 返回 None、偏好中无外部脚本开关，属厂商限制，无法绕
- 因此当前只启用 Blender 一套（8 个工具）；达芬奇 8 个工具代码完整保留但默认关闭
- 开关口径：环境变量 DCC_ENABLE，默认 blender；装 Studio 并开启外部脚本后改为 blender,resolve
- 架构口径：Blender 用 App 内插件 + 127.0.0.1:9879 HTTP 桥（令牌 X-Bridge-Token）；DSH 跑在容器，容器经 host.docker.internal 直连宿主端口，代码与令牌需 docker cp 进容器
- 部署口径：MCP 条目写在容器 /root/.dsh/profiles/web/cordis.patch.yml，改完必须 docker restart dsh-linux 才生效
>>>>>>> e4c5de7 (notes: 记录 DCC 连接器（达芬奇 / Blender） 的决策)
