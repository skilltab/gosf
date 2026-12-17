# Go 工程化重构 Skill

`gosf` 用于重构或审查 Go 代码，包括拆分长函数和统一错误处理。同一函数或方法内禁止嵌套 `if`、`for` 等控制流。先对条件取反，将分支整理为同级的多路 `if`，再按职责提取未导出方法。纯重构默认保持可观察行为。修改 Go 代码后，运行目标项目的测试和 `golangci-lint`，并确认 `gosec` 已覆盖目标范围。

完整规范见 [SKILL.md](SKILL.md)。要让 Zed 发现此 Skill，可将 `SKILL.md` 放到目标项目的 `.agents/skills/gosf/`，或个人目录 `~/.agents/skills/gosf/`，然后在新会话中使用。

例如「用 `gosf` 重构这个函数，消除控制流嵌套并保持现有错误语义，只验证受影响的包。」
