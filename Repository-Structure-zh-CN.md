# 仓库结构

```text
tianlu-skills/
├── dao/
├── laws/
├── index/
├── adapters/
├── overlays/
├── incubator/
├── eval/
└── docs/
```

## 分层规则

- 元规则放 `dao/`。
- 具体方法放 `laws/`。
- 路由、依赖、作用域、冲突放 `index/`。
- 运行时打包放 `adapters/`。
- 项目、组织、机器或个人的方法脉络放 `overlays/`。
- 未验证的新方法放 `incubator/`。
- 验证提示和期望行为放 `eval/`。

## 圆环归位

- 有偏输入从 `incubator/`、阅读记录或 overlays 进入。
- 中立机制只有在作用域、证据、失败模式和边界清楚后，才生成到 `dao/` 或 `laws/`。
- 方法之间的关系放进 `index/`。
- 有作用域的变体打包到 `adapters/` 或 `overlays/`。
- `eval/` 决定方法应该升格、保留、修订还是废止。
