# 天箓 Skills Wiki

天箓 Skills 是一套中性的 Agent 工作流方法系统。

它记录方法、适用域、依赖、冲突、适配层、局部法脉和验证用例，让 Agent 工作流知识能够演化，而不绑定某个运行时或某个项目。

English home: [Home](Home)

## 从这里开始

- [核心概念](Concepts-zh-CN)
- [方法圆环](Method-Cycle-zh-CN)
- [仓库结构](Repository-Structure-zh-CN)
- [贡献说明](Contributing-zh-CN)
- [English Home](Home)

## 三字模型

```text
dao   = 源
laws  = 集
index = 序
```

天箓不是一个 skill 清单，而是一套方法系统：新方法从 incubator 进入，被标注适用域，通过 index 建立关系，经 adapters 落地，并由 eval 验证。

## 方法圆环

```text
吸收有偏输入 -> 生成中立方法 -> 组合有偏变体 -> 再次吸收
```

圆环从有作用域的材料开始：仓库、事故、运行时、工具、项目或任务。天箓先把它作为带证据的输入吸收，再抽出机制、容纳局部偏向，生成中立可复用的方法；之后把中立方法重新组合成面向具体场景的有偏变体。这个变体如果仍保留来源、作用域、证据和边界，就可以再次回流为新的输入。

中立是循环里的可复用中间形态，不是终点。有偏变体因为适配真实场景才有用；真正危险的是隐藏作用域，或者没有经过证据审查就冒充普遍方法。

这个循环不是单向升格，而是一个圆：承载有偏输入，生成中立方法，创造有偏变体，再让有价值的实践回到下一轮有偏输入。

简短不变量是：承是有偏相位，生是中立相位，创又回到有偏相位。天箓接收有偏实践，抽取中立通用的中间形态，再把这个中间形态重新组合成新的有偏实践。这个圆可以无限组合；有偏变体是预期结果，但必须保留来源、作用域、证据和边界。

承和创都是有作用域相位，生是中立中间相位。创出的变体不能因为来自中立方法就直接冒充普遍法；经过实践后，它要作为新的有偏输入回到下一轮循环。

相位约束见：[方法圆环](Method-Cycle-zh-CN)。

## 当前种子法族

- Agent 编排
- 浏览器与运行时
- CI 与 DevOps 工作流
- 证据与验法
- 安装与供应链
- MCP、工具与授权
- 记忆与学习

## 当前整理

- 本地 skill 盘点：https://github.com/strmforge/tianlu-skills/blob/main/docs/local-skill-inventory.md
- Skill 作用目录：https://github.com/strmforge/tianlu-skills/blob/main/docs/skill-role-catalog.md
- Codex 信息流到方法适配：https://github.com/strmforge/tianlu-skills/blob/main/adapters/codex/feed-to-method.md

## 仓库

主仓库：https://github.com/strmforge/tianlu-skills
