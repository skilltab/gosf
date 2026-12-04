# Go 工程化重构 Skill

`gosf` 用于重构或审查 Go 代码：拆分长函数、降低嵌套、统一错误处理，并用目标项目已有的测试和 `golangci-lint` 验证改动。纯重构默认保持可观察行为。

完整规范见 [SKILL.md](SKILL.md)。要让 Zed 发现此 Skill，可将 `SKILL.md` 放到目标项目的 `.agents/skills/gosf/`，或个人目录 `~/.agents/skills/gosf/`，然后在新会话中使用。

示例请求：「用 `gosf` 重构这个函数，降低嵌套并保持现有错误语义；只验证受影响的包。」
