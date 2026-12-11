---
name: gosf
description: 按工程化约定重构和审查 Go 代码，降低函数复杂度、消除函数和方法内的控制流嵌套、统一返回和错误处理，为改动中的非简单功能补充单元测试，并用测试和 golangci-lint 验证行为。适用于整理旧代码、拆分长函数、清理代码异味和修复 lint 告警。
---

# Go 工程化重构

## 适用范围

- 用户要求重构或审查 `Go` 代码、降低复杂度、统一团队风格，或修复指定的 `lint` 告警时使用。
- 仅要求审查时，给出问题位置、影响和建议，不修改代码。用户只要求修复特定问题时，不借机重构无关模块。
- 重构默认保持可观察行为。除非另有要求，不改变公开 API、错误匹配结果、对外数据格式、操作顺序、并发语义或资源生命周期。发现疑似缺陷时，先说明证据和影响，不把行为修复混入纯重构。
- 优先遵循目标项目的 `AGENTS.md`、`go.mod`、`CI`、`lint` 配置和已有约定。本 `Skill` 的风格默认值不覆盖项目规则，也不构成新增依赖或修改配置的授权。

## 执行流程

1. **确认范围和基线**：定位目标函数、调用方、现有测试和项目的 `Go` / `lint` 版本。多模块仓库先确认目标模块或 `go.work`。遇到复杂路径，先梳理成功、失败和有副作用的分支；条件允许时运行相关测试，区分已有失败与新回归。
2. **选择最小改动**：按下文的分支规则组织控制流，使用清晰命名和职责拆分。只为实际存在的变化点提取接口，不引入无用的包装层。不要手改生成文件；如果必须调整生成结果，先定位源模板或生成器。
3. **保护行为**：为改动中的非简单功能编写或更新对应的单元测试，见下文「单元测试」。
4. **验证并交付**：每次改完 Go 源码后，先按「方法排序」整理所有已修改文件中的方法，再运行格式化、测试和 `lint`。
   复查 `diff`，确认方法顺序符合约定，且改动范围内没有控制流嵌套。
   逐一检查每个直接 `return` 的分支，确认其分支体只有这一条语句，并检查每个函数或方法的返回次数。
   检查改动范围内是否按「创建值的指针」选择初始化方式；复查方法参数和结构体字段是否按重要程度、逻辑关联性排序，以及参数分组、字段分组和组间空行是否符合约定。构造初始化必须与字段声明顺序一致。
   `new(T)` 后有字段赋值时，检查最后一次赋值与实际使用之间的空行。
   检查需要补测试的 Go 源码文件与单元测试文件是否一一对应。只保留任务相关变更，并说明改动、验证结果和剩余风险。

## 函数结构与声明

- 对于复杂逻辑，按职责拆成所属结构体的未导出方法。辅助逻辑即使不访问实例状态，也归入负责该行为的结构体。避免为缩短行数把紧密相关的逻辑任意切碎。
- 函数和方法默认不超过 **80 行**（从声明到闭合花括号，含空行和注释；项目已有计数方式时以其为准）。接近上限先检查是否混入独立职责；强拆会割裂完整逻辑时，保留并说明原因。
- **函数和方法中的局部变量只要能等价声明，就必须使用 `:=`**。需要零值时直接用相应类型的零值初始化，例如 `decoded := ""`。需要保留特定类型时，可用显式转换，例如 `limit := int64(0)`。只有 Go 语法要求使用 `var`（如包级变量），或无法用 `:=` 保持原有类型、作用域和初始化行为时，才保留 `var`。改写时检查 `err`、命名结果等同名变量是否被遮蔽，给已有变量赋值时使用 `=`。

### 签名换行与参数分组

- **函数和方法的声明行不超过 120 个字符时保持单行，超过 120 个字符才换行。** 按格式化后的单行写法计数，从 `func` 算到开花括号 `{`，包含接收者、方法名、参数、返回值和空格。例如 `func (sb *scoreBoard) collectScores(raw json.RawMessage, final bool) {` 保持单行。
- **参数按重要程度优先、逻辑关联性其次排序。** 先放决定方法主要行为的核心参数，再放身份、上下文和选项等辅助参数；同一重要程度内，按业务逻辑将强相关参数连续排列。表达同一组业务数据的参数必须放在同组，不因类型不同而拆分；例如 `owner`、`kind` 和 `values` 同属一次配置写入，应连续排列，年月日等共同表达一个日期的参数也必须同组。
- 换行时，保持参数顺序和调用契约；只有职责独立的参数组之间才插入空行，不得为了凑组数拆开强相关参数。修改已有公开方法时，不为格式排序改变公开 API；如确需调整顺序，先确认所有调用方、接口实现和兼容性。多行参数列表的最后一个参数也要加逗号。

```go
func (s *settings) add(
	ctx context.Context,

	owner uint64, kind settingKind, values map[string]any,
) {
}

func (c *calendar) date(
	year, month, day int,
) time.Time {
	return time.Date(year, time.Month(month), day, 0, 0, 0, 0, time.UTC)
}
```

- 多行签名的重要参数可以单独占一行，并用 `参数名 类型, // 注释` 说明用途或约束。保持单行的签名可在声明上方说明重要参数。

## 标识符命名

- **项目自有 Go 标识符中的 `ID` 统一写作 `Id`**，例如 `Id`、`UserId`、`getById`；未导出标识符以该词开头时用 `id`，例如 `id`、`idGenerator`。外部接口和既有公开契约沿用原有拼写。

- **在 `if` 或 `else if` 的初始化语句中用 `:=` 接收调用返回的错误时，用被调用函数或方法名的首字母小写加 `e` 命名。** 例如 `Gets` 的错误变量为 `ge`，`Parses` 的错误变量为 `pe`。需要向外返回该错误时，将它赋给外层的命名返回值 `err`；不得在短声明中再次声明 `err`，以免遮蔽命名返回值。
- **名称冲突时，依次将调用名称的第二、第三个字母转为小写并追加到前缀，直到名称可用。** 每次保留此前缀中的字母，并将 `e` 放在末尾。例如 `Parses` 先尝试 `pe`，若已占用则尝试 `pae`，仍有冲突则尝试 `pare`。
- **调用结果只用于后续条件或该分支时，优先放入 `if` 初始化语句，不要先在外层赋值再检查。** 需要赋给命名返回值时，使用按调用名生成的局部错误变量，再显式赋给命名结果。若结果必须在 `if` 语句外继续使用，才在外层声明或赋值。

```go
if results, total, ge := c.cc.Gets(ctx, &req.Pagination, req.Account, req.Type); ge != nil {
	err = ge
} else if configurations, pe := c.gp.Parses(ctx, results); pe != nil {
	err = pe
} else {
	rsp = paging.NewStack(total, &req.Pagination, configurations)
}
```

## 映射类型注释与字面量

- **声明 `map` 类型时，用中文块注释分别说明键和值的含义。** 书写格式为 `map[K/* 键注释 */]V/* 值注释 */`，例如 `map[uint64/* 用户编号 */]string/* 用户姓名 */`。
- 读取 `map` 中的键时，先用双值形式检查键是否存在，再按需进行类型断言；不要只做单值读取后假定键存在。对于 `map`，即使 map 为 `nil`，双值索引也安全地返回零值和 `false`。
- 以 `gofmt` 的输出为准。格式化可能将键注释放到 `]` 后、值类型前，例如 `map[uint64] /* 用户编号 */ string /* 用户姓名 */`。
- **非空 `map` 字面量一律换行，每个键值对单独起一行，即使只有一个键值对。** 在每个键值对末尾加逗号，右花括号另起一行。

```go
value = map[string] /* 配置项 */ any /* 配置值 */ {
	"compact": *req.Compact,
}
```

## 创建值的指针

- **创建新值并取得其指针时，优先使用 `new(T)`。** 构造函数直接返回结构体字面量时，按「字段分组与构造初始化」执行。
- `new(T)` 创建 `T` 的零值。需要非零初值时，分配后再初始化，保留原有初值、求值顺序和副作用。
- **`new(T)` 后有字段初始化赋值时，在最后一条赋值与随后实际使用字段的语句之间空一行。** `new(T)` 后直接使用实例时，无需因这条规则插入空行。

```go
request := new(Request)
request.Id = id

c.send(request.Id)
```

```go
request := new(Request)
c.send(request.Id)
```

## 最小可见性与包归属

- **方法默认不导出**。仅在其他包确实需要调用，或必须满足含导出方法的接口契约时才导出。结构体、字段和构造函数也遵循最小可见性：没有跨包使用需求就不导出；不要预先暴露字段或添加访问方法。
- **实现结构体优先放在职责最匹配、可导入范围最小的 `internal` 包**。同包使用的结构体留在所属包并保持未导出，不为隐藏类型额外拆包；确需在多个包之间共享的实现，放在能覆盖实际调用方的最窄 `internal` 子树。例如，仅供 `billing` 及其子包使用的支付实现，优先放在 `billing/internal/payment`，而不是根级 `internal/payment`。在 `internal` 包内也只导出跨包调用所必需的标识符。
- **仅暴露调用方必须依赖的契约**。外部调用方不需要依赖具体实现时，不在公开签名、字段或嵌入类型中泄露实现细节；也不为隐藏实现而引入没有实际价值的接口或包装层。确实需要公开具体类型时，只暴露必要的构造入口和方法。
- **保持已有 API 兼容**。收紧既有可见性或迁移类型前，检查跨包引用、接口实现、序列化和公开签名。仓库内没有调用方不代表无人使用；如会改变公开 API 或可观察行为，先说明影响并确认迁移范围。

## 结构体与接收者

- **结构体定义文件以结构体名命名**。将结构体名按单词转为小写下划线形式，缩写视为一个单词。例如将 `orderService` 定义在 `order_service.go`，将 `HTTPClient` 定义在 `http_client.go`。
- **接收者名称取结构体名中每个单词的首字母**，统一用小写。同一结构体的所有方法使用相同的接收者名。连续大写的缩写按一个单词处理，例如 `Client` 用 `c`，`orderService` 用 `os`，`HTTPClient` 用 `hc`。
- **优先使用指针接收者**，例如 `(hc *HTTPClient)`。修改已有值接收者时，先确认接口实现、调用方和副本语义仍然兼容。
- **包级函数仅用于构造结构体和满足 Go 工具链的入口要求**。构造函数可用 `NewClient` 或 `newClient` 等名称。工具链入口包括 `main`、`init` 和由 `go test` 发现的测试入口。其余逻辑均声明为所属结构体的方法，包括包内辅助逻辑。

### 字段分组与构造初始化

- **结构体字段按重要程度优先、逻辑关联性其次排序，并按职责分组，组间空一行。** 先放结构体核心职责直接依赖的字段，再放身份、上下文、缓存或派生状态等辅助字段；同一职责内的字段连续声明。字段排序不以类型、名称或字母顺序为依据。
- **构造函数默认未导出**，除非其他包确实需要创建该类型，且公开构造入口符合最小可见性与 API 兼容要求。
- **优先直接返回结构体字面量**，避免仅为返回值创建局部变量；仅在初始化字段需要引用正在构造的实例时，先创建实例、逐项赋值并返回该实例。不要使用 Go 命名返回值。
- **构造初始化必须与字段声明的排序、分组完全一致。** 直接返回结构体字面量与创建实例后逐项赋值都遵循字段声明顺序，同组不空行，组间空一行；确保依赖在首次使用前完成初始化。
- 构造函数中依赖实例状态的回调优先实现为结构体的未导出方法，注册实例的方法值。此类字段引用当前实例时，可先创建实例再赋值。
  从闭包迁移时，核对捕获值与字段读取的时机，保持回调行为。

```go
// 公司仓储负责访问公司数据。
type Company struct {
	engine *xorm.Engine

	table *entity.Company
}

func newCompany(gd get.Database) *Company {
	return &Company{
		engine: gd.Engine,

		table: new(entity.Company),
	}
}
```

```go
// 配置控制器负责处理配置请求。
type Configuration struct {
	cc   *console.Configuration
	time *callback.Time

	gp core.StringParser[entity.Configuration, configuration.GetRsp]
	dp core.StringParser[entity.Configuration, configuration.DeleteRsp]
}

func newConfiguration(cc *console.Configuration, time *callback.Time) *Configuration {
	ctrl := new(Configuration)
	ctrl.cc = cc
	ctrl.time = time

	ctrl.gp = core.NewStringParser[entity.Configuration, configuration.GetRsp]().Callback(ctrl.setResponse).Build()
	ctrl.dp = core.NewStringParser[entity.Configuration, configuration.DeleteRsp]().Build()

	return ctrl
}

func (c *Configuration) setResponse(
	_ context.Context, from *entity.Configuration, rsp *configuration.GetRsp, _ ...string,
) error {
	rsp.Value = from.Value
	if rsp.Value == nil {
		rsp.Value = make(map[string]any)
	}

	return c.time.Set(&from.Model, &rsp.Time)
}
```

## 方法排序

目标项目已有排序约定时，以项目约定为准。否则，同一文件内按接收者类型分组；`T` 和 `*T` 的方法归为一组。组内默认按以下顺序排列：

1. 类型声明及其构造函数（如 `NewClient`），让读者先看到如何创建实例。
2. 导出方法，按职责或使用顺序组织；生命周期方法按 `Open` → 使用方法 → `Close` 排列。实现同一个接口的方法较多时，可放在一起。
3. 未导出方法，按主要调用方的阅读顺序排列。同一职责的辅助方法相邻放置。

例如 `type Client` → `NewClient` → `(*Client).Open` → `(*Client).Do` → `(*Client).Close` → `(*Client).send` → `(*Client).parseResponse`。

- **每次修改 Go 源码后，对每个已修改文件中的全部方法执行排序。** 即使只修改方法体，也要把顺序有误的现有方法移到对应位置。
  排序限于已修改文件内部，优先按职责和调用顺序排列。
- 移动声明时保留随附注释和指令。不要借方法排序调整包级变量初始化或 `init` 函数的顺序。

## 分支与循环

**同一函数或方法内禁止控制流嵌套。** `if`、`for`（含 `range`）、`switch` 和 `select` 的主体或分支内均禁止再写这些控制流结构。同级控制流可以连续出现，同一条 `if` / `else if` / `else` 链算一层。

发现嵌套时，按以下顺序处理。

1. **先尝试对条件取反，整理为同级的多路 `if` 分支。** 互斥路径用 `if` / `else if` / `else` 表达，无法继续处理的前置条件可用取反后的守卫提前 `return`。保留原有的匹配优先级、短路求值和副作用。
2. **仍有嵌套时，按职责将部分逻辑提取为所属结构体的未导出方法。** 原位置调用该方法，调用方和提取出的每个方法都应保持控制流平坦。循环内的判断可提取到方法中，由顶层循环条件或项目已有的遍历接口决定是否继续。

- **分支体直接返回时，体内只能有一条 `return` 语句。** 适用于 `if`、`else if`、`else` 及 `switch`、`select` 的各个 `case` 或 `default`。
  这条规则优先于命名返回和空行约定。分支需要先赋值、记录日志或清理资源时，优先用同级分支共用末尾的 `return`，必要时按职责提取方法。
- **分支体直接用 `break` 或 `continue` 跳转时，体内只能有对应的一条语句。** 重组循环时保留原有的处理顺序、迭代范围和退出条件。
- **分支体使用 `fallthrough` 时，体内只能有一条 `fallthrough` 语句。** 它只能直接写在表达式 `switch` 的非末尾分支中。若原分支在跳转前还有其他操作，改为显式复用下一分支的处理逻辑，保持原来的执行顺序和副作用。原本通过 `fallthrough` 进入下一分支的路径应跳过该分支的匹配条件求值。
- **函数或方法末尾只有少量条件性操作时，优先用正向 `if`。** 无返回值时让函数自然结束。使用命名返回且已有回退值时，若失败路径只需保留回退值，优先用 `if value, le := load(); le == nil` 更新结果，最后共用一次裸 `return`。多条路径共用末尾操作时，把输入准备和状态写入放在同级分支中，保持原有求值顺序和副作用。
- **无返回值的函数或方法在末尾处理互斥结果时，优先把相邻的提前返回合并为 `if` / `else if` / `else`。** 例如，错误分支记录日志，成功分支执行业务操作，两条路径执行后都自然结束。用正向条件圈定需要执行的路径，让无需处理的情况自然结束。前置条件失败会跳过多个后续处理阶段时，仍可使用守卫分支。改写时逐条核对原本会执行的语句及执行顺序，尤其是后续共享的状态写入、日志和清理操作。
- 默认用 `if` / `else if` / `else` 表达不同条件；同一个值有多项候选、需要类型分派，或 `switch` 能避免重复求值并更清晰时，保留或使用 `switch`。

温室读数示例用同级分支选择提示文案，再根据通知开关决定是否写入提示。

```go
type greenhouseReading struct {
	frost      bool
	overheated bool
}

func (gr *greenhouseReading) updateNotice(enabled bool, notice *string) {
	message := ""
	if gr.frost {
		message = "温度过低"
	} else if gr.overheated {
		message = "温度过高"
	}

	if enabled && message != "" {
		*notice = message
	}
}
```

计分板示例用守卫跳过空输入，用同级分支处理解码结果，并把暂存或发布分数的选择交给未导出方法。

```go
type scoreBoard struct {
	pending   int
	published int

	lastError error
}

func (sb *scoreBoard) collectScores(raw json.RawMessage, final bool) {
	if len(raw) == 0 || string(raw) == "null" {
		return
	}

	score := 0
	if ue := json.Unmarshal(raw, &score); ue != nil {
		sb.lastError = ue
	} else if score >= 0 {
		sb.recordScore(score, final)
	}
}

func (sb *scoreBoard) recordScore(score int, final bool) {
	if final {
		sb.published = score
	} else {
		sb.pending = score
	}
}
```

瓷砖验收示例用 `slices.ContainsFunc` 判断是否有裂纹，发现裂纹后将整批瓷砖标为待复检。该示例适用于 Go 1.21 及以后版本。

```go
type tile struct {
	cracked bool
}

type tileBatch struct {
	needsReview bool
}

func (tb *tileBatch) inspect(tiles []tile) {
	if slices.ContainsFunc(tiles, tb.isCracked) {
		tb.needsReview = true
	}
}

func (tb *tileBatch) isCracked(item tile) bool {
	return item.cracked
}
```

### 查询结果校验

- **查询结果的互斥路径按查询错误、记录缺失、记录身份或归属不符、其他业务约束不符、成功的顺序处理。**
  保留输入守卫，用同一条 `if` / `else if` / `else` 链消费查询结果。前面的分支已经排除某种情况时，后面的分支省略对应的重复条件。
  按契约将返回同一错误的条件合并，例如用 `||` 合并记录编号与账户不符的判断。所有失败条件均已覆盖时，末尾 `else` 直接设置成功结果。
- 按目标方法的契约处理查询未命中和字段不匹配。纯重构保留各路径原有的返回值和错误。用户要求补齐错误时，复用项目已有的错误构造方法，并验证受影响路径的返回值和错误。

下例的目标契约约定，查无记录返回 `Nodata`，记录编号或账户不符返回 `Nonownership`。
原实现中查询未命中或记录编号不同会返回 `(nil, nil)`，采用此契约时这两条路径会返回对应错误。

```go
func (c *Configuration) getById(
	ctx context.Context,
	id, account uint64,
	typ constant.ConfigurationType,
) (result *entity.Configuration, err error) {
	if id == 0 || !c.matchesType(typ) {
		return
	}

	configuration := new(entity.Configuration)
	configuration.Id = id
	configuration.Account = account
	configuration.Type = typ

	if exists, ge := c.dc.Get(ctx, configuration); ge != nil {
		err = c.error.GetData(c.name, id, ge)
	} else if !exists {
		err = c.error.Nodata(c.name, id)
	} else if configuration.Id != id || configuration.Account != account {
		err = c.error.Nonownership(c.name, account, configuration.Account)
	} else if typ != constant.ConfigurationTypeUnknown && configuration.Type != typ {
		err = c.error.Exception(
			"配置不符合要求", constant.CodeConfigurationTypeNotCorrect, field.New("type", configuration.Type),
		)
	} else {
		result = configuration
	}

	return
}
```

## 返回与空行

- 函数或方法最外层的 `return` 前已有语句时，按项目的 `nlreturn` 配置留空行，默认留一空行。
  分支中的 `return` 是唯一语句，紧接分支头下一行。保留原有求值顺序和副作用。
- 守卫分支结束后，如果接下来的语句开始新的处理阶段，用空行分隔，例如分开解码、合并和编码。紧接操作的错误检查与该操作放在同一段。
- **优先共用一处 `return`，每个函数或方法最多三处。** 使用命名结果时，所有 `return` 都必须是裸 `return`；需要返回非零值或错误时，先赋给命名结果，再裸 `return`。检查结果零值、部分成功结果及 `defer` 对结果的读写。
- 保留清晰的守卫分支；不要仅为合并 `return` 而改成 `if/else`。命名结果的默认值符合守卫分支的返回契约时，直接裸 `return`。需要构造非零返回结果时，先赋值再裸 `return`。
- 校验失败应返回零值时，先用局部变量承接可能失败的操作，校验通过后再赋给命名结果。需要在条件中检查该操作时，优先用带初始化语句的 `if`；错误变量必须使用不同于命名结果的名称，避免短声明遮蔽结果。

下面的虚构示例用 `if` 初始化读取结果和错误，错误赋给命名返回值；后续分支检查 map 键是否存在，再断言值类型。map 索引支持 nil map，且整个分支链保持在函数第一层。

```go
func (s *sensor) hasReading(ctx context.Context, name string) (present bool, err error) {
	if readings, re := s.loadReadings(ctx); re != nil {
		err = re
	} else if value, exists := readings[name]; exists {
		present, _ = value.(bool)
	}

	return
}
```

例如，类型不匹配时返回命名结果的零值，保留守卫分支并使用裸 `return`：

```go
func (c *Configuration) Add(
	ctx context.Context, configuration *entity.Configuration[bo.ContextConfig],
) (affected int64, err error) {
	if !c.matchesType(configuration.Type) {
		return
	}

	configuration.Type = c.typ
	affected, err = c.engine.Context(ctx).Table(c.table).Insert(configuration)

	return
}
```

下面的方法在校验通过后才给 `event` 赋值，因此守卫分支返回空字符串。

```go
func (d *Direct) payloadEventType(payload map[string]json.RawMessage) (event string) {
	kind := payload["type"]
	decoded := ""
	if len(kind) == 0 || json.Unmarshal(kind, &decoded) != nil || strings.ContainsAny(decoded, "\r\n") {
		return
	}
	event = decoded

	return
}
```

`restoreCompletedTools` 先把 `restored` 初始化为 `data`。末尾仅在编码成功时更新它，并保留编码前对 `payload` 的写入。

```go
payload["response"] = encodedResponse
if encodedFrame, me := json.Marshal(payload); me == nil {
	restored = string(encodedFrame)
}

return
```

## 错误、资源与并发

- 项目已采用 `github.com/goexl/exception` 时，按其现有用法构造或包装错误，不混用风格。未引入该依赖时，不因重构强行新增；`fmt` 的普通格式化用途，以及 `errors.Is`、`errors.As` 等错误匹配能力，不属于替换对象。
- 保持哨兵错误、错误类型和包装链的可匹配性。只在能提供有用上下文的层包装错误；不要忽略错误、重复记录同一个错误，或为通过 `err113` 改变已有错误契约。
- 成功获取资源后及时安排释放，先检查获取错误再访问资源。HTTP 响应体和数据库行集应按原有所有权关闭；遍历 `*sql.Rows` 后检查 `rows.Err()`。拆分循环时注意，循环体内的 `defer` 会在所在函数返回时执行，而不是每次迭代结束时。
- 保持 `context.Context` 的取消与超时传播，并保留锁的范围、通道关闭责任和 goroutine 的退出条件。不能确认并发语义等价时，先补验证，不做机械改写。

## 单元测试

- **简单功能无需新增单元测试**，例如直接读写字段或不改变输入、输出和错误的薄转发。
  改动仅涉及简单功能且没有对应测试文件时，不创建占位文件。是否简单看行为，不看代码行数；输入校验、错误转换等仍须测试。
- **需要测试的 Go 源码文件对应同目录下唯一的同名 `_test.go` 文件**，例如 `configuration.go` 对应 `configuration_test.go`。
  同一源码文件的多个函数或方法共用该测试文件，不按函数拆分，也不把多个源码文件的测试合并到同一个文件。
- 已有对应测试文件时，在原文件补充用例，不另建文件。覆盖改动涉及的成功、边界和错误路径；适合时使用表驱动测试。
  断言可观察结果和错误契约，不写空测试或无断言的占位用例。

## 格式化、测试与静态检查

1. 用 `gofmt` 格式化改动的 Go 文件；项目指定其他格式化入口时，优先走现有脚本。
2. 先运行受影响包的 `go test`，再按改动影响和可用环境运行目标模块的 `go test ./...` 或项目 CI 的测试入口。涉及并发且环境支持时，对受影响包补跑 `go test -race`。
3. 所有 Go 代码修改都应通过项目 CI 或脚本使用的 `golangci-lint` 版本和配置。没有项目入口时，确认版本、工作目录与配置来源后，可用 `golangci-lint run` 检查。默认不启用自动修复，以免改写范围外的文件。
4. 重点关注 `nlreturn`、`err113`、`bodyclose`、`rowserrcheck`、`gosec`、`unconvert`、`misspell` 和 `lll`，以目标版本支持且项目已启用的规则为准。用 `golangci-lint linters` 核对实际启用项；不要擅自安装或升级工具、开启规则、添加 `nolint`，或修改 lint 配置来让结果变绿。
5. 如工具缺失、环境不满足、测试超时或遇到已有告警，报告实际运行的命令、未通过或未运行的原因，不把未验证当作通过。

## 版本记录

版本号从 `0.0.1` 开始，每次从最右位加一。每位取值为 `0` 到 `9`，满十归零并向左进一位，例如 `0.0.9 → 0.1.0`、`0.9.9 → 1.0.0`。

- `0.3.11` 规定方法参数和结构体字段按重要程度、逻辑关联性排序，并要求构造初始化与字段声明顺序一致。
- `0.3.10` 要求避免短声明遮蔽命名错误结果，优先使用 `if` 初始化，并在 map 读取时检查键是否存在；补充虚构示例。
- `0.3.9` 明确函数签名按参数的逻辑关联性分组，强相关参数不得因类型不同拆组，并替换为虚构示例。
- `0.3.8` 将分支与循环章节中的三段项目示例替换为虚构示例，并更新相关签名示例。
- `0.3.7` 规定非空 `map` 字面量的键值对逐行书写，补充单个键值对的示例。
- `0.3.6` 规定 `if` 中的局部错误变量发生命名冲突时，逐字母扩展调用名称前缀。
- `0.3.5` 规定 `if` 和 `else if` 初始化语句中的局部错误变量按调用名称的首字母加 `e` 命名，并同步更新示例。
- `0.3.4` 规定项目自有 Go 标识符中的 `ID` 写作 `Id`，并同步更新示例。
- `0.3.3` 规定查询结果的分支顺序和重复条件的化简方式，补充 `getByID` 示例并标明错误契约变更。
- `0.3.2` 明确构造初始化须保留字段定义顺序和组间空行，补充结构体字面量示例和交付检查。
- `0.3.1` 规定构造函数默认未导出，优先直接返回结构体字面量；仅字段需要引用当前实例时先创建实例再赋值，并禁止使用命名返回值。
- `0.3.0` 规定签名参数分组超过两组时才在组间空行。
- `0.2.9` 规定映射的键和值使用中文块注释，并说明格式化后的注释位置。
- `0.2.8` 明确 `new(T)` 后直接使用实例时无需插入空行。
- `0.2.7` 要求 `new(T)` 后的字段初始化与实际使用之间空一行。
- `0.2.6` 要求每次修改 Go 源码后整理已修改文件中的全部方法，并在交付前复查方法顺序。
- `0.2.5` 将创建新值指针时优先使用 `new(T)` 的规则扩展到所有位置，并同步更新交付检查。
- `0.2.4` 明确构造函数优先使用 `new`，字段与赋值按职责分组并空行分隔，补充回调示例。
- `0.2.3` 允许简单功能不新增单元测试，保留需要测试时的文件一一对应规则。
- `0.2.2` 要求为新增或修改的 Go 源码编写单元测试，并检查源码与测试文件一一对应。
- `0.2.1` 明确分支单语句规则优先于命名返回和空行约定，补充正反示例和交付检查。
- `0.2.0` 禁止函数和方法内的控制流嵌套，明确先取反并平铺分支，再按职责提取方法。
- `0.1.9` 将单语句分支规则扩展到 `fallthrough`。
- `0.1.8` 将 `break` 的单语句分支规则扩展到 `continue`。
- `0.1.7` 规定退出循环的分支体只能包含一条 `break` 语句，并补充同条件的处理与退出示例。
- `0.1.6` 规定直接返回的分支体只能包含一条 `return` 语句。
- `0.1.5` 明确无返回值方法末尾的互斥结果优先合并为多路分支。
- `0.1.4` 规定签名的 120 字符换行阈值、参数分组和行尾注释格式。
- `0.1.3` 补充命名返回的末尾条件赋值规则，以及处理阶段之间的空行约定。
- `0.1.2` 优先使用多路分支或条件取反压平嵌套。
- `0.1.1` 将控制流嵌套上限设为两层，并补充同级分支示例。
- `0.1.0` 补充无返回值函数末尾的条件性操作规则，保留各分支的共享副作用。
- `0.0.9` 要求局部变量能等价声明时必须使用 `:=`。
- `0.0.8` 明确前置守卫与无返回值函数末尾互斥分支的写法。
- `0.0.7` 明确多处返回默认使用命名返回，保留显式返回时须说明原因。
- `0.0.6` 增加结构体定义文件的命名规则。
- `0.0.5` 补充接收者命名、指针优先和业务逻辑归属结构体的规则。
- `0.0.4` 补充最小可见性原则与实现结构体的 `internal` 包归属规则。
- `0.0.3` 补充同一文件内按接收者分组的方法排序规则。
- `0.0.2` 补充触发场景、重构流程、规则例外和验证步骤；去重 `nlreturn`，移除未在官方清单中列出的 `err13`。
- `0.0.1` 初始版本。
