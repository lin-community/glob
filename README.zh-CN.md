# glob

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin 零依赖 glob 模式匹配库 —— 支持 `*`、`**` 递归通配段、`?`、字符类、花括号分支及目录树匹配，保证非指数级时间复杂度。

## 功能特性

- **路径与文本匹配**：
  - `Match(pattern, path)` —— 标准路径通配，`*` 与 `?` 不跨越 `/`，`**` 匹配零个或多个路径段（`**/*.lin`、`src/**/test_*.lin`、`a/**`、`**/foo`）。
  - `MatchText(pattern, text)` —— 纯文本通配，`*` 与 `?` 匹配包括 `/` 与换行符在内的任意字符。
  - `MatchFold(pattern, path)` —— ASCII 大小写不敏感的路径通配，自动将 Windows `\` 分隔符归一化为 `/`。
- **丰富的模式语法**：
  - 字符类 `[abc]`、范围 `[a-z0-9]`、取反类 `[!a-z]` 与 `[^0-9]`、边界字面量 `[-a]` / `[]a]` 及 UTF-8 标量匹配。
  - 反斜杠字符转义（`\*`、`\?`、`\[`、`\{`、`\\`）以及 `Escape(literal)`。
  - 顺序与嵌套花括号分支（`*.{lin,toml,md}`、`{src,tests/{unit,e2e}}/**/*.lin`）。
  - 通过 `Validate(pattern)` 执行严格语法校验，拒绝未闭合 `[...]`、非法范围 `[z-a]`、未闭合 `{...}` 与末尾悬空 `\` 转义。
- **非回溯线性/多项式性能**：采用两级非回溯通配引擎与 Thompson NFA，确保 `a*a*a*a*a*a*b` 与 `**/a/**/a/**/b` 等病态模式不会发生指数级回溯爆炸。
- **批量过滤与文件系统发现**：提供预编译 `Pattern.Compile`、`Filter(pattern, paths)`、零扩容 `Pattern.FilterInto(paths, out)` / `EscapeInto(literal, sb)` 以及带前缀剪枝并按 `/` 相对路径排序的 `FindInDir(rootDir, pattern)` / `FindFilesInDir(rootDir, pattern)`。
- **结构化错误处理**：所有可能失败的 API 均返回 `! GlobError`，并通过 `GlobErrorKind`（`InvalidInput`、`Parse`、`LimitExceeded`、`Io`）精确分类错误原因。

## 安装

```toml
[dependencies]
"lin-community/glob" = "0.2.3"
```

```bash
lin add lin-community/glob
lin fetch
```

## 使用示例

```lin
import glob

pub fun Main() -> I64 {
	let ok = match glob.Match("src/**/*.{lin,toml}", "src/internal/glob.lin") {
		.Ok(v) => v
		.Err(_) => return 1
	}
	Println(ok.ToString()) // true

	let files = ["README.md", "lin.toml", "src/glob.lin", "src/glob_test.lin"]
	let matched = match glob.Filter("src/*_test.lin", files) {
		.Ok(list) => list
		.Err(_) => return 1
	}
	for path in matched {
		Println(path) // src/glob_test.lin
	}
	0
}
```

## 性能基线

在官方 `Lin 0.22.0-rc.1`（`aarch64-macos`，`0 unsafe` 纯 Lin）下实测：

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| 基准 | 中位数（`0.2.2` -> `0.2.3`） | 吞吐量 | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchGlobPathMatch` | 882.8 ns -> **241.8 ns** (3.65x) | 118.3 MB/s | 0 B | 0 (原 3) |
| `BenchGlobExtremeWildcards/star_128` | 3.5 µs -> **273.2 ns** (12.8x) | 446.9 MB/s | 0 B | 0 (原 2) |
| `BenchGlobExtremeWildcards/globstar_48` | 2.1 µs -> **53.9 ns** (39.0x) | 1.68 GB/s | 0 B | 0 (原 6) |
| `BenchGlobExtremeWildcards/inline_nfa_48` | 56.8 µs -> **1.4 µs** (40.6x) | 64.2 MB/s | 0 B | 0 (原 16) |

## 许可证

Apache-2.0
