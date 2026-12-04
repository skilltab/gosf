---
name: gosf
description: 按工程化的Go语言规范重构代码。
---

# Golang Refactor With Specification Skill

## 目标

经过重构后的 `golang` 代码，需达到如下要求：

- 逻辑简单易懂。
- 代码无明显异味。

## 基础规范

1. 对于复杂逻辑，抽象成私有方法；
2. 使用 `xx := xx` 代替 `var xx`；
3. 每个方法行数不超过 `80` 行。

## 分支语句

1. 优先使用 `if else if else` 多路分支语句而不是 `switch` 语句。
2. 优化超过3层 `if` `for` 嵌套。

## 返回语句

1. 返回前必须空一行，如果是在语句体内，可以通过重复判断来达到目的，例如：

```go
if xx { // Bad
  xx

  return
}
```

```go
if xx { // Good
  xx
}
if xx {
  return
}
// 这儿需要空一行再写其它语句
```

2. 优先使用命名返回，只包含一个 `return` 的方法除外。

```go
func (m *Messages) Path(from constant.Path) string { // Good
	return strings.ReplaceAll(from.String(), "/chat/completions", "/messages")
}
```

```go
func (m *Messages) Path(from constant.Path) (path string) { // Bad
	return strings.ReplaceAll(from.String(), "/chat/completions", "/messages")
}
```
3. 命名返回方法语句体中不允许出现 `return xx`，例如：

```go
func xx() (result string) {
  xx := ""

  return // Good
}
```

```go
func xx() (result string) {
  xx := ""

  return xx // Bad
}
```

## 错误处理

1. 使用 `github.com/goexl/exception` 替代 `errors` 包和 `fmt` 包。

## 代码检查

所有代码修改都必须通过 `golangci-lint` 检查，规则包括：

1. nlreturn。
2. err13。
3. err113。
4. nlreturn。
5. bodyclose。
6. rowserrcheck。
7. gosec。
8. unconvert。
9. misspell。
10. lll。

## 版本记录

- v1.0：初始版本。
