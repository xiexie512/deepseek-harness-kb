# 生态修复与微藻工程知识库

本分支从“教材卡片索引”扩展为可执行、可审计的工程与实验知识包。新增指南面向人与 AI 共同使用，核心要求是：**来源可追溯、公式可复算、假设有标签、结果有边界、实测与演算不混淆。**

## 快速入口

| 顺序 | 文档 | 内容 |
|---|---|---|
| 00 | [证据与 AI 契约](guides/00-reading-and-evidence.md) | 证据等级、单位、AI 输出格式、禁止把假设当实测 |
| 01 | [修复项目规划](guides/01-restoration-planning.md) | CSM、参照系统、目标、方案筛选、决策门、适应性管理 |
| 02 | [微藻培养与反应器](guides/02-microalgae-cultivation.md) | 开放/封闭系统、生长、生产率、光/碳/pH/DO、标定和重复 |
| 03 | [物料与能量衡算](guides/03-mass-energy-balance.md) | 水/溶质/气体/固相、元素收支、负荷、闭合误差、能耗 |
| 04 | [P&ID 与控制](guides/04-pid-instrumentation-control.md) | 管线表、材质、实际流速反算、仪表、因果联锁、图审 |
| 05 | [土壤修复分区](guides/05-soil-remediation-zones.md) | 对照/缓冲、负荷、迁移、采样深度、终点与退出 |
| 06 | [实验与数据 QA/QC](guides/06-sampling-qa-uncertainty.md) | 实验设计、空白/加标、校准、统计、不确定度、数据完整性 |
| 07 | [安全与合规](guides/07-safety-and-compliance.md) | 化学品、CO₂、压力、生物与环境释放风险、人工复核 |
| 08 | [200 L × 3 演算](guides/08-biotwin-200l-example.md) | 三线启动与日运行、蒸发闭合、土壤面积、间歇输送管径 |
| — | [来源总表](guides/references.md) | SER、生态环境部、EPA、Eurachem、NIST、OpenStax、ISA |

## 模板

- [实验与计算记录](templates/experiment-record.md)：假设、原始数据、校准、QC、结果和复核一页关联。
- [物料衡算输入](templates/mass-balance-input.json)：可交给确定性工具的结构化骨架，所有示例值均标为假设。

## 旧教材卡片

[教材卡片索引](index.md) 与 [原始笔记目录](textbooks/notes/) 仍保留，用于寻找阅读方向。它们是二手整理，不是原始证据；书目信息、版次和章节须与原书/出版社复核。

## 给 AI 的检索纪律

1. 先读本目录与 `guides/00-reading-and-evidence.md`，再读具体主题。
2. 数值计算优先调用实验室/BioTwin 确定性工具，并保留输入、公式、单位和校验。
3. 只找到教材卡片或搜索摘要时，结论标 `待原始来源复核`。
4. 对真实场地、排放、安全联锁、施工和健康风险输出，标 `待人工复核`。
5. 不用“保证真实/绝对准确”代替证据；明确报告哪些部分已验证、哪些仍待标定。

维护入口：`guides/references.md` 记录来源核对日期；内容变更应同步更新 `llms.txt` 与 `llms-full.txt`。
