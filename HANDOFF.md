# HANDOFF

更新于 2026-12-01。**v0.5.1 已提交并打 tag `v0.5.1`**（本机 Claude，在 engine-word v0.4.0 Phase 7 的会话里照「改用到的引擎」做的；站主在提问里定了当轮修、所有引擎和 App 一起改钉）。等站主 push。v0.5.0 及以前的已推上 GitHub。

> 准则（2026-12-01，总仓库 `docs/decisions/0017`，见 `CLAUDE.md`「二」「三」）：引擎的会话能直接改用到它的 App；所有引用统一钉最新 tag；v1.0.0 只是完全体的标志，不冻结。

## 本版

- find 修 Bug：查询开头或结尾是横线、紧挨着拉丁字母时（`-MM—YYYY-MM`、`self-`），整句找不到。原文里夹在两个字母中间的横线归一化时去掉了，查询那头的横线却留着。`Finder` 现在先去掉那头的横线去比，比上了再看原文那一侧（隔着空白、软连字符也算）是不是横线：是就连横线一起交回，不是就不算命中（`src/find.rs` 的 `Edges`、`trim_dashes`；设计稿 §5.3）。
- engine-word 在公开的论文模板（南开的「YYYY-MM—YYYY-MM」）上随机截句去找时发现。
- 版本 0.5.1（`Cargo.toml`、`Cargo.lock`、`src/lib.rs`）；`CHANGELOG.md`、`ROADMAP.md`（各引擎用到哪一版）、`README.md`、设计稿 §5.3。

## 验证

- `./scripts/check.sh`：通过（fmt、三组 test 和 clippy）。
- `cargo check --target aarch64-unknown-linux-gnu --all-targets --features encoding,clean`：通过。
- `tests/find.rs` 加 `dashes_at_query_edges_match_words_joined_in_the_text`（7 组：两头、换行断词、那一侧没有横线的不中、数字旁的横线照旧）。
- 调用方：engine-word 的真实副本核对（公开模板 12 份）里那一处找回原处了，见 engine-word 的 `HANDOFF.md`。

## 已知问题、留给以后

- 报价函数只能交一个数：「算不出」只在引擎自己的代码里用（`Book::approval(None)`）；工具包里报不出数的工具要报上限。
- 废纸篓是改名挪进 `~/.Trash`，Finder 的「放回原处」用不了。
- 按词找只在一个单元里找；整句是子串匹配；「换行变空格」的查法找不到（同 v0.3.0）。

## 等站主

- push 提交和 tag `v0.5.1`（**最先推它**，用到它的引擎才能钉上）：

  ```bash
  cd ~/Documents/GitHub/personal-engine-studio/engine-core && git push origin main && git push origin v0.5.1
  ```

## 下一步

别的等各引擎提需求再出 v0.x。已经有人提的：按词找用比整句大的单元（engine-excel）。
