---
name: gosf
description: 按工程化的Go语言规范重构代码。
---

# Golang Refactor Specification Skill

## 目标

经过重构后的 `golang` 代码，需达到如下要求：

- 逻辑简单易懂。
- 代码无明显异味。

## 规范

1. 优先使用命名返回，只包含一个 `return` 的方法除外；
2. 命名返回方法语句体中不允许出现 `return xx`；
3. 优先使用 `if else if else` 多路分支而不是 `switch` 语句；
4. 对于复杂逻辑，抽象成私有方法；
5. 使用 `xx := xx` 代替 `var xx`；
6. 优化超过3层 `if` `for` 嵌套；
7. 每个方法行数不超过 `80` 行。

## 版本记录

- v1.0：初始版本。
