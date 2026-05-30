# 贡献说明

添加方法前先回答：

- 触发场景是什么？
- 机制是什么？
- 支撑证据是什么？
- 失败模式是什么？
- 防止越界的边界是什么？
- 适用域是什么？

## 适用域标签

- runtime-neutral：运行时中性
- adapter-specific：适配层专属
- overlay-specific：局部法脉专属
- incubating：孵化中
- deprecated：已废弃
- unsafe：不安全

不要把运行时专属断言写进中性文件。
