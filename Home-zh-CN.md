# 天箓 Skills Wiki

天箓 Skills 是一套中性的、分层的 agent 工作流方法系统。

它记录可复用方法、适用域、依赖、冲突、适配层、局部变体和验证用例，让工作流知识可以演化，而不绑定某一个运行时、项目或个人工作方式。

English home: [Home](Home)

## 从这里开始

- [核心概念](Concepts-zh-CN)
- [方法循环](Method-Cycle-zh-CN)
- [仓库结构](Repository-Structure-zh-CN)
- [产出方法](Playbooks-zh-CN)
- [运行维护](Operations-zh-CN)
- [贡献说明](Contributing-zh-CN)
- [English Home](Home)

## 三字模型

```text
tiandao = 源
laws    = 基础法集
playbooks = 产出法集
index   = 序
```

天箓不是 skill 清单，而是方法系统：新方法从孵化入口进入，被标注适用域，通过索引建立关系，经适配层落地，并由 eval 验证。

## 方法循环

```text
吸收有域输入 -> 生成中性方法 -> 组合有域变体 -> 回流为有域输入
```

循环从有适用域的材料开始：仓库、事故、运行时、工具、项目、组织、机器、个人或任务。天箓先把它作为带证据的输入吸收，再抽取机制并容纳局部偏向，生成中性可复用的方法；之后把中性方法重新组合成面向具体场景的有域变体。这个变体如果仍保留来源、适用域、证据和边界，就可以再次回流为新的输入。

中性是循环里的可复用中间形态，不是终点。有域变体因为适配真实场景才有用；真正危险的是隐藏适用域，或者没有经过证据审查就冒充普遍方法。

相位约束见：[方法循环](Method-Cycle-zh-CN)。

## 当前种子法族

- Agent 编排
- 浏览器与运行时
- CI 与 DevOps 工作流
- 证据与 eval
- 安装与供应链
- MCP、工具与授权
- 记忆与学习

## 产出方法

产出方法是面向具体成果的方法卡。它们帮助 agent 生成可审阅的有用产物，而不是把每个任务都变成 gate。

当前产出方法索引：[产出方法](Playbooks-zh-CN)

## 当前整理

- 本地 skill 盘点：https://github.com/strmforge/tianlu-skills/blob/main/docs/local-skill-inventory.md
- Skill 作用目录：https://github.com/strmforge/tianlu-skills/blob/main/docs/skill-role-catalog.md
- Eval 边界：https://github.com/strmforge/tianlu-skills/blob/main/eval/README.md
- 运行维护：[Operations zh-CN](Operations-zh-CN)

## 仓库

主仓库：https://github.com/strmforge/tianlu-skills
