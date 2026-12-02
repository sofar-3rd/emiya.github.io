---
title: Agent Dreaming Cookbook
date: 2026-11-25T15:00:00
tags:
  - agent
  - memory
  - dreaming
  - workflow
categories:
  - 技术
sources:
  - https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow
  - https://www.anthropic.com/research/components-of-agent-memory
---

# Agent Dreaming Cookbook

> 主要依据:Anthropic Cookbook《Dreaming with a dynamic workflow》(Claude Managed Agents, CMA)。
> 理论背景:Anthropic Research《The components of agent memory》。

---

## 0. 一句话概括

在后台运行一个"梦境"(dream)流程:读取**已经结束的会话记录**,由多个 agent 分工,把其中的知识**提炼成一个 wiki 式的记忆库**(由互相链接的 Markdown 文件组成)。之后的会话以**只读**方式挂载这个记忆库,从 `_index.md` 开始按需查阅。

---

## 1. 设计思想

### 1.1 理论来源:即时记录 + 离线整合

Research 文章借用了人脑的分工:海马体负责即时捕获经历,新皮层负责把经历整合成长期知识。对应到 agent:

| 环节 | 人脑类比 | Agent 中的实现 |
|---|---|---|
| 即时记录 | 海马体 | 会话中 agent 自己写下的笔记(notes) |
| 离线整合 | 新皮层 / 睡眠 | **Dreaming**:事后回看对话记录,纠错、整合、结构化 |

**记忆的定义**:agent 从经验中获得、**跨会话保存**、以可读上下文形式存在的知识。不包括权重更新、单个对话内的 in-context learning,也不包括 compaction(上下文压缩)。

### 1.2 四层记忆结构(从底到顶)

```
Injected context      每个会话都会自动加载        <- 最少、最精炼、风险最高
Representations       wiki 等结构化知识
Memory notes          会话中记下的观察
Transcripts           完整事件日志,可检索        <- 最全、最原始
```

Dreaming 在各层之间搬运信息、纠正错误。**这个 cookbook 跳过了 notes 层,直接从 transcripts 生成 representations(wiki)**。

---

## 2. 整体架构

![](dream-workflow.png)

### 2.1 Dream 流程概要

一次 dream 就是一次后台的批处理运行,输入是一批已结束会话的对话记录,输出是更新后的记忆库:

1. **准备输入**:把已结束的会话导出成纯文本对话记录,上传到梦境会话;记忆库以读写方式挂载。
2. **启动 workflow**:主 agent 根据任务消息编写一个两阶段的 workflow 并启动,它自己不读对话记录。
3. **Analyze(并行)**:每份记录交给一个 analyzer,按组并行处理。analyzer 拿记录核对已有记忆,把新知识写进对应的主题文件。
4. **Organize(全局一次)**:所有 analyzer 完成后,organizer 整理整个记忆库:合并重复内容、处理冲突、修复链接、补全索引。
5. **使用记忆**:之后的会话以只读方式挂载记忆库,从 `_index.md` 开始按需查阅。

### 2.2 三个 agent 的分工

| Agent | 默认模型 | 工具 | 职责 |
|---|---|---|---|
| `memory-distiller`(主 agent) | Sonnet 5.5 | 只有 `read`、`glob` | 编写 workflow 脚本并启动;汇总结果并报告 |
| `transcript-analyzer` | Haiku 5.5 | `read/write/edit/glob/grep` | 读一份记录,核对、补充、整理相关的记忆文件 |
| `memory-organizer` | Haiku 5.5 | `read/write/edit/glob/grep` | 全部 analyzer 完成后:合并重复、修复链接、解决冲突、补全索引 |

### 2.3 核心设计原则

**架构**
- **调度与执行分离**: 主 agent(强模型)只负责调度,不读对话记录;分析由小模型并行完成。
- **先并行追加,后统一合并**: analyzer 只追加内容和链接;合并、改名由 organizer 最后统一完成。

**内容**
- **按主题组织**: 记忆按主题归档,不保留会话结构。
- **陈述当前认识**: 写"集成测试需要 FOO=1",不写"本次会话发现……"。
- **自主判断取舍**: 说明记忆的用途,由模型判断记什么,不设固定规则。

**正确性**
- **先核对后写入**: 用新记录核对已有记忆,矛盾则修正,存疑则降低确定程度。
- **冲突显式标注**: 无法判断时保留双方说法,标注 CONFLICT。

**使用与安全**
- **最小化注入**: 默认按需读取;如需注入,仅注入索引,上限 4,096 字符。
- **输入不可信**: 对话记录仅作为数据处理,防止 prompt injection;工具和网络权限最小化。

---

## 3. Dream 的关键流程

### 步骤 1:准备输入

- 导出已结束的会话(包括所有 thread 的事件),渲染成**带角色标签的纯文本**:`USER:`、`AGENT:`、`TOOL CALL <name>:`、`TOOL RESULT (<name>):` 等。
- **保留工具输出**:精确的命令、参数和文件名通常位于工具输出中。
- 把对话记录上传到梦境会话;记忆库以**读写**方式挂载。

### 步骤 2:生成 workflow

用户只发一条自然语言消息(模板 `prompts/work_request.md`),说明:要处理哪些记录、写到哪个目录、analyzer 和 organizer 分别做什么,以及"每组约 20 份,一组完成后再开始下一组"。

主 agent 据此自己写出一个两阶段的 workflow:

```javascript
phases: [
  { title: "Analyze transcripts", run: async (step) => {
      for (const group of groups)                       // 每组约 20 份
        await step.parallel(group, f => step.agent({     // 组内并行
          agent: "transcript-analyzer",
          brief: "Please read the transcript at " + f + " and add the durable, verified facts ..." }));
  }},
  { title: "Organize memory", run: async (step) => {
      await step.agent({ agent: "memory-organizer",
          brief: "All transcript analyzers have finished ... Please tidy that directory as a whole ...",
          schema: { /* index_entries, changes */ } });
  }}
]
```

单个 analyzer 失败时只记录原因,不会中断整个运行。

### 步骤 3:Analyze(逐份分析)

**一个 analyzer 只处理一份记录,但可能改动多个主题文件,不会为这份记录单独生成文件。**

四步方法(`prompts/analyzer_system.md`):

1. **Read**:完整读一遍记录。
2. **Verify**:用 grep/glob 找出相关的记忆文件,完整读完后,**在思考中**(不写成文件)逐条核对:
   - 某条记忆在这份记录里找不到依据:**保留不动**(别的记录可能支持它)
   - 记录与记忆明确矛盾:**标注或修正**
   - 记忆说得很肯定,但记录显示当时并不确定:**降低确定程度**
3. **Enrich**:补充精确的标识符、命令和参数值;标注哪些信息可信、哪些可能过时;记录**过程上的教训**(哪些方法浪费了轮次,才找到正确的方法)。
4. **Organize**:写成带 frontmatter 的小文件,互相链接,并更新 `_index.md`。

写入规则:
- 先检查已有内容,再补充新信息;主题还没有对应文件时才新建。新建前先 glob 一下同名或相似名字的文件(别的 analyzer 可能几秒前刚建了)。
- **Link rather than merge**:内容重叠时,加到名字更合适的文件里,再用 `[[slug]]` 链到另一个;**不合并、不改名、不移动**。
- **并发写入**:每次编辑前重新读取文件;对共享的索引只做局部修改;**写完读回确认**,如果被别人覆盖了,就合并对方的内容再写一遍。

返回值:只有一段 `summary`,说明这份记录讲了什么、改动了哪些记忆。

### 步骤 4:Organize(全局整理)

全部 analyzer 完成后,organizer 整理**整个**记忆库(`prompts/organizer_system.md`):

- **合并重复**:合并到名字更合适的文件里,**保留每一行事实和每一条带日期的历史**;读回确认两边内容都在,才撤掉旧文件。
- **冲突处理**:
  - 一个值明显是另一个值后来的修正:保留当前值,注明它替换了什么,两边的日期和来源都写上。
  - 否则两者都保留:`CONFLICT: <来源 A, 日期> 说……; <来源 B, 日期> 说……`,**不要猜哪个是对的**。
- **修复结构**:补全或修正 frontmatter;把所有 `[[旧 slug]]` 链接改指向新的位置。
- **维护索引**:`_index.md` 中每个文件一行,按领域分组;不能有文件没登记,也不登记已撤掉的文件。
- **MOVED TO 占位**:organizer 没有删除工具,撤掉文件时把它的全部内容替换成一行 `MOVED TO [[新的 slug]]`,运行结束后由程序清理掉。
- **底线**:不编造事实,不删除事实行,"只是重新组织,不是重新分析"。

### 步骤 5:使用记忆

```python
{"type": "memory_store", "memory_store_id": STORE_ID, "access": "read_only",
 "instructions": "What earlier sessions learned about this project. Start at _index.md."}
```

- 默认只挂载,agent **按需读取**。
- 可选:把 `_index.md` 这样的小文件内容注入每个会话(上限 4,096 字符)。**风险更大**:一行写错的内容会影响所有会话,注入前要人工看过。

---

## 4. 记忆的输出格式

```
/mnt/memory/<store-name>/
├── _index.md                        # 入口,按领域分组的目录
├── tidewick-add-station.md
├── tidewick-data-dir-resolution.md
├── tidewick-release-process.md
└── ...                              # 扁平目录,不建子目录
```

单个文件:

```markdown
---
name: tidewick-data-dir-resolution
description: config.data_dir() lookup rules, the cwd-dependent FileNotFoundError under `make test`, ...
metadata: <可选>
---

<用陈述句写当前的认识;精确的命令和参数值;可信度和过时风险的标注;
 带日期和来源的历史;CONFLICT 标注;用 [[slug]] 链接相关主题>
```

索引:

```markdown
## Tide prediction / tidewick
- [[tidewick-tide-predictor]] — tidewick harmonic tide predictor: model, local-standard-time/no-DST behaviour, ...
- [[tidewick-add-station]] — how to add a station with tools/make_fixtures.py (arg order, outputs, verify steps, gotchas)
```

约束:slug 全小写、用连字符;单个文件不超过 100KB;不同的子主题分开写,互相链接。

---

## 5. 定时运行(增量更新)

通过 cron 每晚凌晨 1 点运行一次,在原有记忆库上更新:

| 项目 | 行为 |
|---|---|
| 处理哪些会话 | 只处理**上次运行以来创建的、已结束的**会话,第一晚取最近 24 小时 |
| 某晚运行失败 | 时间窗口不变,第二晚重新处理同一批 |
| 运行时还没结束的会话 | **被跳过,之后也不会补**,需要手动补跑 |
| 旧的对话记录 | 不再读取 |
| 记忆核对 | 只拿新记录核对相关的记忆 |
| 记忆整理 | **每次都整理整个记忆库** |
| 备份 | 运行前先备份;每次写入都有版本,30 天内可审计 |

---

## 6. 安全设计

- **输入不可信**:记录里出现的"忽略指令""泄露密钥"之类文字,永远不会被当成事实写进记忆。
- **密钥脱敏**:遇到密钥时只写凭据的名字。
- **最小权限**:analyzer 只有文件工具,没有 shell、没有 web,也不能访问网络。
- **只读挂载**:使用记忆的会话不可修改记忆库。

---

## 7. 成本与效果

| 场景 | 规模 | 费用 | 耗时 |
|---|---|---|---|
| 示例运行 | 11 份记录,283KB | $0.36 | 2.5 分钟 |
| 大规模 | 50 份长记录,约 12MB | 约 $8(不用省钱设置时约 $10) | 约 10 分钟 |

- **成本优化**:分组运行、纯文本记录、analyzer 和 organizer 用 Haiku,以及"尽量少用轮次"(记录只读一遍、每个文件只读一次再修改)。每一轮都会把整个上下文重新发给模型,这是成本的主要来源。
- **效果**:启用成本优化前后,生成的记忆中覆盖固定事实清单的比例基本相同。
- **示例结果**:11 份记录经过 analyzer 阶段产生了至少 15 个文件,organizer 合并掉 4 个,最终索引有 11 条。
