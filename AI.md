# AI / Agent 学习笔记

## 一、Agent 基础概念

**Agent（智能体）** 是基于大模型构建的自动执行任务系统，可以：

* 理解用户需求
* 调用工具
* 获取数据
* 执行任务
* 返回结果

核心能力：

```
理解 → 推理 → 行动 → 反馈
```

---

# 二、Agent 运行模式

Agent 通常使用 **ReAct（Reasoning + Acting）模式**。

### ReAct 模式

```
Thought → Action → Observation → Final Answer
```

流程说明：

1. **Thought（思考）**

   大模型分析问题，决定下一步操作。

2. **Action（行动）**

   调用工具，例如：

   * API
   * 数据库
   * MCP
   * 脚本

3. **Observation（观察）**

   获取工具返回的结果。

4. **Final Answer（最终回答）**

   基于推理和数据生成最终结果。

示例：

```
用户：北京今天的天气？

Thought: 需要获取天气数据
Action: 调用天气API
Observation: 返回天气数据
Final Answer: 北京今天晴天，气温25℃
```

---

# 三、Agent Skill

**Skill（技能）** 是给大模型提供的能力模块，用于教大模型如何处理特定任务。

作用：

```
让大模型学会如何完成某类任务
```

Skill 通常包含三层结构。

---

## 1 元数据层（Metadata Layer）

始终加载。

内容包括：

* skill 名称
* 描述

示例：

```
name
description
```

---

## 2 指令层（Instruction Layer）

存放在 `skill.md` 中，除 **name 和 description** 外的内容。

特点：

* 按需加载
* 指导模型如何执行任务

---

## 3 资源层（Resource Layer）

资源层用于提供数据或执行脚本。

包括：

### reference

用于 **读取资料**。

例如：

```
reference.md
examples.md
```

### script

用于 **执行脚本**。

特点：

```
script 只会执行，不会读取
```

---

# 四、Skill 目录结构

Skill 创建在：

```
/User/.claude/skill
```

文件夹名称就是 skill 名字。

示例：

```
.claude
 ├─ skill
 │   └─ explain-code
 │        ├─ skill.md
 │        ├─ reference.md
 │        └─ examples.md
```

---

# 五、Skill 示例

```
---
name: explain-code
description: Explains code with visual diagrams and analogies.
Use when explaining how code works or when the user asks "how does this work?"
---

When explaining code, always include:

1. Start with an analogy
2. Draw a diagram (ASCII)
3. Walk through the code step-by-step
4. Highlight a gotcha

Keep explanations conversational.
```

示例资源：

```
## Additional resources

- For complete API details, see [reference.md](reference.md)
- For usage examples, see [examples.md](examples.md)
```

---

# 六、MCP（Model Context Protocol）

MCP 用于：

```
给大模型提供数据和工具
```

作用：

* 连接外部系统
* 提供实时数据
* 扩展 AI 能力

常见用途：

* 数据库访问
* 文件系统
* API 服务
* 开发工具

---

# 七、RAG（Retrieval-Augmented Generation）

RAG = **检索增强生成**。

核心思想：

```
先检索资料 → 再生成答案
```

解决问题：

* 大模型知识过期
* 减少幻觉
* 提高准确性

---

## RAG 工作流程

```
分片 → 索引 → 召回 → 重排 → 生成
```

---

### 1 分片（Chunking）

将文档拆分为小块。

常见方式：

* 按字数
* 按段落
* 按页码
* 按章节

---

### 2 索引（Indexing）

通过 **Embedding** 将文本转换为向量。

步骤：

```
文本 → Embedding → 向量
```

然后存入：

```
向量数据库
```

例如：

* Milvus
* Pinecone
* Weaviate
* Chroma

---

### 3 召回（Retrieval）

步骤：

```
用户问题 → Embedding → 向量
```

然后查找：

```
最相似的向量
```

特点：

* 成本低
* 速度快
* 准确率较低

---

### 4 重排（Rerank）

对召回结果重新排序。

选择：

```
相似度最高的前 N 条
```

特点：

* 成本高
* 耗时长
* 准确率高

---

### 5 生成（Generation）

将检索结果作为上下文提供给大模型：

```
LLM + Context → Answer
```

---

# 八、Function Call

Function Call 允许大模型：

```
调用外部函数
```

流程：

```
用户问题
↓
模型识别需要调用函数
↓
返回函数参数
↓
执行函数
↓
返回结果
↓
生成答案
```

常见用途：

* 查询数据库
* 调用 API
* 执行计算
* 调用工具

---

# 九、Hooks

Hooks 用于：

```
在特定事件触发自动执行逻辑
```

例如：

* AI 修改文件后触发
* 任务完成后触发
* 命令执行前触发

常见用途：

* 自动格式化代码
* 自动测试
* 自动提交 Git

```
```
