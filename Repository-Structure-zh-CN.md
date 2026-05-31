# 仓库结构

```text
tianlu-skills/
|-- tiandao/   # 源：生命周期、适用域、升格、冲突
|-- laws/       # 集：具体可复用方法
|-- index/      # 序：路由、依赖、作用域、冲突
|-- adapters/   # 运行时适配打包
|-- overlays/   # 项目、组织、机器或个人范围的方法脉络
|-- incubator/  # 新方法入口
|-- eval/       # 测试提示、期望行为、种子 oracle
|-- docs/       # 中英文文档
`-- scripts/    # 本地完整性检查
```

## 分层规则

- 源原则放在 `tiandao/`。
- 具体可复用方法放在 `laws/`。
- 路由、依赖、适用域和冲突放在 `index/`。
- 运行时专属打包放在 `adapters/`。
- 项目、组织、机器或个人范围的方法脉络放在 `overlays/`。
- 未验证的新方法放在 `incubator/`。
- 验证提示和期望行为放在 `eval/`。
- 可重复运行的仓库检查放在 `scripts/`。

## 循环归位

- 有域输入从 `incubator/`、阅读记录、适配层或 overlay 进入。
- 中性机制只有在适用域、证据、失败模式和边界清楚后，才生成到 `tiandao/` 或 `laws/`。
- 方法之间的关系记录在 `index/`。
- 有域变体打包到 `adapters/` 或 `overlays/`。
- `eval/` 决定方法应该升格、保留、修订还是退役。

## 完整性检查

在主仓库中运行：

```bash
node scripts/route-lint.mjs
node scripts/check-local-skill-inventory.mjs
node eval/run-oracle-check.mjs
node eval/run-answer-check.mjs eval/seed-answers.jsonl
```

这些检查保护当前索引和种子 eval。它们不能替代独立评审或运行时适配测试。
