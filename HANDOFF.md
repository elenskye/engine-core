# HANDOFF

更新于 2026-11-29。**v0.5.0 已提交并打 tag `v0.5.0`**（本机 Claude，在 engine-txt v0.3.3 的会话里照「改用到的引擎」做的，计划在 engine-txt 的 `ROADMAP.md`「v0.3.3」，站主看过）：段落的稳定编号 `stable_id`。等站主 push。v0.4.1 及以前的已推上 GitHub。

> 准则（2026-12-01，总仓库 `docs/decisions/0017`，见 `CLAUDE.md`「二」「三」）：引擎的会话能直接改用到它的 App（Pith、Pomelo、Peck；直接、间接用到和正在接的都算），动之前必读 App 的 `CLAUDE.md`、照它的规矩做；App 没在做新版时改钉、改接口算补丁号，照 App 的规矩装正式版。改已有接口不用再先问，同一轮把用到它的引擎和 App 都改好（在 App 的会话里改照旧先问）。所有引用统一钉最新 tag，用法的差别写进文档。v1.0.0 只是完全体的标志，不冻结。

## 本版

- `src/stable_id.rs`：`normalized`、`of`、`assign`（设计稿 §11，`decisions/0009`）。统一字只去空白、全角 ASCII 换半角；FNV-1a 64 + `fmix64`，取 40 位，8 个 Crockford base32 小写字母数字；一份文件里重复的加 `-2`、`-3`。不加 feature、不加依赖。
- 版本 0.5.0（`Cargo.toml`、`Cargo.lock`、`src/lib.rs` 的版本测试）；`CHANGELOG.md`、`ROADMAP.md`、`README.md`、设计稿目录树和 §11。

## 验证

- `./scripts/check.sh`：见下（发版前跑过，通过）。
- `cargo check --target aarch64-unknown-linux-gnu --all-targets --features encoding,clean`：通过。
- 写死的编号另用 Python 照同一算法算过一遍，一样。二十万段不同的字没有撞号超过 2 对。
- 调用方：engine-txt v0.3.3 用 `[patch]` 指本机这份接上，它的 `check.sh` 和真实文件核对见它的 `HANDOFF.md`。

## 已知问题、留给以后

- 报价函数只能交一个数：「算不出」只在引擎自己的代码里用（`Book::approval(None)`）；工具包里报不出数的工具要报上限。
- 废纸篓是改名挪进 `~/.Trash`，Finder 的「放回原处」用不了。
- 按词找只在一个单元里找；整句是子串匹配；「换行变空格」的查法找不到（同 v0.3.0）。

## 等站主

- push 提交和 tag `v0.5.0`：`cd ~/Documents/GitHub/personal-engine-studio/engine-core && git push origin main && git push origin v0.5.0`。**先推它**：engine-txt 推上去以后才能从本机路径换回钉 tag、打 `v0.3.3`。

## 下一步

engine-web 要段落的稳定编号时改钉 v0.5.0，用 `stable_id::assign`。别的等各引擎提需求再出 v0.x。
