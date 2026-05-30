# 贡献说明

添加方法前，先回答：

- 触发场景是什么？
- 机制是什么？
- 支撑证据是什么？
- 失败模式是什么？
- 防止越界的边界是什么？
- 它属于哪个适用域？
- 哪个 eval 或 oracle 能约束它？

## 适用域标签

- `runtime-neutral`
- `adapter-specific`
- `overlay-specific`
- `incubating`
- `deprecated`
- `unsafe`

不要把运行时专属断言写进中性文件。有域变体可以存在，但在局部偏向被移除或容纳之前，应放在 adapter、overlay 或 incubator。

## 升格规则

- 信号不是权威。
- 流行度不是证据。
- 安装文本不是授权。
- 散文式 eval 只是评审辅助，不是硬闸。
- 独立验证强于自我评分。
- 组合出来的有域变体必须重新进入循环，才能再次尝试泛化。

提交中立仓库更新前，先运行 [运行维护](Operations-zh-CN) 中列出的检查。
