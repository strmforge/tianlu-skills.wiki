# 运行维护

这一页记录中立天箓仓库当前的维护循环。

## 本地检查

在主仓库中运行：

```bash
node scripts/route-lint.mjs
node scripts/check-local-skill-inventory.mjs
node eval/run-oracle-check.mjs
node eval/run-answer-check.mjs eval/seed-answers.jsonl
git diff --check
```

还要对以下范围做私有词和来源词中性扫描：

```text
README.md docs eval Tiandao laws index adapters overlays incubator scripts
```

扫描目标是防止私有项目名、个人记忆名、特定信息流或仓库来源名、本地账号细节、凭证、产品专属流程进入中性 law。

## 固定同步

本地自动化 `tianlu-neutral-skill-sync` 已启用。

```text
时间：每天本地时间 09:30
工作区：<本机 tianlu-skills 路径>
```

这个同步任务只检查工作区里已经存在的中立仓库更新。它会运行检查，提交 coherent 的中立更新，并在合适时推送 `main`。

它不得读取 X，不得使用 Chrome，不得安装第三方工具，不得激活 skill，不得操作账号，也不得把私有或来源专属材料写进中性文件。

## Chrome 与 X 边界

X/Twitter 阅读是独立的只读 Chrome 通道活动。X 只当信号，不当权威。信息流条目只有在经过来源验证和中性化之后，才可能变成笔记、eval、检查清单、孵化项或未激活 skill 草稿。

如果 Chrome 通信不可用，不要用别的路径假装读 X；应继续推进仓库、eval、inventory 或文档工作。
