# CHANGELOG

公共接口变化和各引擎的接入说明。发版以 Git tag 为准。

## v0.5.1

- **find 修 Bug**：查询从半个词开头、或在半个词收尾，那一头带横线（`-MM—YYYY-MM`、`self-`）时整句找不到：原文里夹在两个字母中间的横线归一化时去掉了，查询那头的横线却留着。现在那头的横线先不比，比上了再看原文那一侧是不是横线，交回的范围连横线（设计稿 §5.3）。engine-word v0.4 Phase 7 用公开的论文模板核对时发现。
- 接口不变，不加依赖。

### 各引擎怎么接

改钉 `v0.5.1`，什么都不用改。

## v0.5.0

- **段落的稳定编号 `stable_id`**（设计稿 §11，`decisions/0009`）：`of(字)` 交回 8 个字母数字的编号，只看这一段自己的字，空白、全角半角不算；`assign(一串字)` 给一份文件依次编号，重复的加 `-2`、`-3`；`normalized(字)` 是算编号用的那份字。engine-txt v0.3.3 先用，engine-web 以后用同一个。
- 别的接口不变，不加依赖。

### 各引擎怎么接

改钉 `v0.5.0` 什么都不用改。要稳定编号的：`engine_core::stable_id::assign(units.iter().map(|u| u.text.as_str()))`，编号放进自己的单元。

## v0.4.1

- **`scripts/clean.sh` 按源码重装 `engine-clean`**：除了版本号，还比本机 engine-core 源码的指纹（记在 `~/.cargo/engine-clean.stamp`）。v0.4.0 只比版本号，开发中改了源码、版本号没变时会一直用旧的那份（v0.4.0 发版前修了「硬链接只算一次」，装着的却是修之前的，算多了约三成）。
- 库的接口不变。各引擎把自己的 `scripts/clean.sh` 换成这一份。

## v0.4.0

- **花钱的规矩 `spend`**（总仓库 `decisions/0011`，设计稿 §9）：`ASK_ABOVE_USD`、`DAY_LIMIT_USD`、`WINDOW`、`LEDGER_DIR_ENV`；`Ledger`（`Shared`、`At(底)`、`Off`）→ `book(引擎, 服务)` → `Book`（`record`、`record_usage`、`entries`、`spent`、`approval`）；`Entry`、`Why`。从 engine-pdf v0.8 搬来。
- **`Toolkit` 照规矩问**：`with_ledger`、`ledger()`；`prepare` 先照账本判断，`Prepared::why()` 交回原因；清单和覆盖只能更严。
- **`run` 要先同意**：要确认的 `Prepared` 得先 `approve()` 再 `run`，否则报 `denied`、不执行（原来 `run` 不管确认）。`call` 和命令行照旧，自己会 `approve`。
- **命令行**：只在要确认时才要 `--yes`，交回的 JSON 多了 `why`（原来一切正金额都要 `--yes`）；没给 `--out` 时附件目录以 `engine-cli-` 开头。
- **清理（feature `clean`）**（总仓库 `decisions/0013`，设计稿 §10）：`clean::{plan, plan_temp, apply, Tier, Kind, Action, Item, Plan, Options, size, human, rel}` 和命令行 `engine-clean`（`required-features = ["clean"]`，App 不用开）；`scripts/clean.sh` 各引擎照抄。
- 别的接口不变。

### 各引擎怎么接

| 引擎 | 要做的 |
| --- | --- |
| 有计费工具的（engine-pdf、engine-web） | 设置里带 `ledger`、`app`，`Toolkit::new(…).with_ledger(同一份)`；服务客户端真花了钱时 `ledger.book(短名, 服务).record_usage(app, &usage)`，模拟的不记；清单里计费工具的确认用 `never`（规矩之外不另问）；命令行测试照新规矩改（小额不再退出码 3） |
| 别的 | 改钉 `v0.4.0` 什么都不用改；命令行里免费工具照旧 |
| App（先 `prepare`、弹卡片、再 `run` 的） | 用户同意后 `run(prepared.approve(), …)`；要不要问看 `needs_confirm()`，原因看 `why()` |
| 全部 | `scripts/check.sh` 开头设 `ENGINE_LEDGER_DIR` 到临时目录；加 `scripts/clean.sh` 和开工钩子（总仓库 GUIDE「五」「清理」） |

## v0.3.0

- **新加 `encoding`（feature `encoding`）**：文字编码的识别和解码，从 engine-txt v0.2 搬来（`decisions/0008`，设计稿 §8）。`decode(bytes, label)` → `Decoded { text, encoding, newline }`；`Encoding`、`DetectedBy`、`Newline`（JSON 同 engine-txt v0.2）；`DecodeError`（`NotText`、`UnknownEncoding`、`BadEncodingName`）；`declared`；再导出 `encoding_rs`。
- 别的接口不变；不开 `encoding` 的引擎改钉 `v0.3.0` 什么都不用改。

### 各引擎怎么接

| 引擎 | 要做的 |
| --- | --- |
| engine-excel | v0.2 Phase 4：`engine-core = { git = …, tag = "v0.3.0", features = ["encoding"] }`，CSV 用 `decode`，`DecodeError` 映射到 `not_spreadsheet` / `unknown_encoding` / 编码名错 |
| engine-txt | v0.3.0：开 `encoding`；`Encoding`、`DetectedBy`、`Newline`、`Decoded` 改成 `pub use engine_core::encoding::…`；`decode` 只留把 `DecodeError` 换成自己 `Error` 的一层；EPUB 用 `engine_core::encoding::declared` |
| 别的 | 不用改 |

## v0.2.1

- **find 归一化修正**：软连字符后跟空格（没有换行）不再当行尾断词拼起来。原来 `all\u{ad} observations`、`between-\u{ad} and` 会被拼成一个词，整句、按词都找不到。接口不变，各引擎改钉 `v0.2.1` 即可。

## v0.2.0

首个可接入的版本：工具包骨架 + 统一 find。接口细节见 `docs/design.md`，照着抄的样子见 `examples/demo`。

### 公共接口

- `tool`：`ToolSpec` 读 `tools/*.json`；`check_all` 自检清单和实现名，`<短名>_find` 另查问法和答法一致；`prepare_args` 预览校验和默认值。
- `call`：`Toolkit::new(状态, 清单, [(名字, Handler::new / Handler::metered)])`；`prepare` → `Prepared`（报价、要不要确认）→ `run`，或 `call` 一次调完；`check_examples` 跑清单里的例子。`Ctx` 交取消、密钥、文件、确认、单价、进度。`ToolError::of(种类)` 只给种类，说明照清单补；`with_usage` 附用量。`Quote::usage` 照报价记用量。
- `overrides`：`Overrides` 按工具名改说明、默认值、上限（只能收紧）、确认方式或关掉；`to_anthropic`、`to_openai` 导出生效的清单。
- `cli`：`run` / `run_with`，命令 `tools`、`describe`、`call`（`--yes`、`--out`、`--json-only`），退出码 0–3；`LocalHost` 本机宿主，测试也能用。
- `find`：`normalize`（带原文映射）；`Query`（JSON 字段同 find 工具参数）、`Finder`、`Hit<L>`、`Found<L>`、`Match`、`Source`；整句优先，没有时按词，按词时每个词各算一处。
- `Cancel`、`Cancelled`（根上导出）。

### 各引擎怎么接

钉 `v0.2.0`，更新各自的 `Cargo.lock`。一个工具一份 JSON 加一个注册名；错误用 `ToolError::of`，说明写在清单里；测试里调 `toolkit.check_examples(&LocalHost { yes: true }.ctx(&cancel))`（要密钥的计费工具自己实现 `Keys`）；命令行 `src/bin/<引擎>.rs` 交回 `cli::run`。

| 引擎 | 接入节点 | 要做的 |
| --- | --- | --- |
| engine-pdf | v0.7.0 Phase 2 起 | 再导出 `Cancel`，`Cancelled` 映射到现有 `Error::Cancelled`；Mathpix 走计费工具（`prepare` 给报价，App 弹确认后 `run`）。Phase 4 的 `pdf_find` 逐物理页扫描，`locate` 把字节区间换成页码、页标签和字框，扫描页标 `Source::Ocr` |
| engine-web | v0.2.0 Phase 4 | `web_extract`、`web_find`；正文块逐块交给 `Finder`，位置是标题路径和第几段，`under` 范围由网页侧限定 |
| engine-word | v0.2.0 Phase 5 | `word_read`、`word_outline`、`word_find`；逐段扫描，位置带正文、表格格子、脚注等 |
| engine-txt | v0.2.0 Phase 5 | `src/cancel.rs` 的占位换成 `pub use engine_core::{Cancel, Cancelled, find::Source}`；`txt_find` 从字节区间收窄到行、段或字幕时间 |
| engine-excel | v0.2.0 Phase 5 | `excel_find` 每格一个单元，位置是表名、单元格和表头 |

## v0.1.0（未打 tag）

- 初始化仓库：开发准则、设计稿、v0.2.0 的 Phase 计划。
- 还没有可用的接口（只有 `VERSION`），别的引擎不要引用这一版。
