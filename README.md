# glob

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency glob pattern matcher for the [Lin](https://github.com/linlang-dev/lin) programming language — supporting `*`, `**` globstar segments, `?`, character classes, brace alternation, and directory tree matching in guaranteed non-exponential time.

## Features

- **Path & Text Globbing**:
  - `Match(pattern, path)` — standard path globbing where `*` and `?` do not cross `/`, and `**` matches zero or more path segments (`**/*.lin`, `src/**/test_*.lin`, `a/**`, `**/foo`).
  - `MatchText(pattern, text)` — pure text globbing where `*` and `?` match any character including `/` and newlines.
  - `MatchFold(pattern, path)` — ASCII case-insensitive path globbing with Windows `\` separators normalized to `/`.
- **Rich Pattern Syntax**:
  - Character classes `[abc]`, ranges `[a-z0-9]`, negated classes `[!a-z]` and `[^0-9]`, boundary literals `[-a]` / `[]a]`, and UTF-8 scalar matching.
  - Backslash character escaping (`\*`, `\?`, `\[`, `\{`, `\\`) plus `Escape(literal)`.
  - Sequential and nested brace alternation (`*.{lin,toml,md}`, `{src,tests/{unit,e2e}}/**/*.lin`).
  - Strict syntax validation via `Validate(pattern)` rejecting unclosed `[...]`, invalid ranges `[z-a]`, unclosed `{...}`, and trailing `\` escapes.
- **Non-Backtracking Linear/Polynomial Performance**: two-level non-backtracking wildcard engine and Thompson NFA ensure pathological patterns such as `a*a*a*a*a*a*b` and `**/a/**/a/**/b` never suffer exponential blowup.
- **Batch Filtering & Filesystem Discovery**: pre-compiled `Pattern.Compile`, `Filter(pattern, paths)`, zero-reallocation `Pattern.FilterInto(paths, out)` / `EscapeInto(literal, sb)`, and `FindInDir(rootDir, pattern)` / `FindFilesInDir(rootDir, pattern)` with prefix pruning and sorted relative `/` results.
- **Structured Error Handling**: all fallible APIs return `! GlobError` with typed `GlobErrorKind` (`InvalidInput`, `Parse`, `LimitExceeded`, `Io`).

## Installation

```toml
[dependencies]
"lin-community/glob" = "^0.2.5"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

## Usage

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

## Benchmarks

Measured with official `Lin 0.22.0` on `aarch64-macos` (`0 unsafe`, pure Lin):

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| Benchmark | `0.2.5` Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchGlobPathMatch` | **304.4 ns** | 94.0 MB/s | 0 B | 0 |
| `BenchGlobExtremeWildcards/star_128` | **325.3 ns** | 375.2 MB/s | 0 B | 0 |
| `BenchGlobExtremeWildcards/globstar_48` | **63.3 ns** | 1.43 GB/s | 0 B | 0 |
| `BenchGlobExtremeWildcards/inline_nfa_48` | **1.9 µs** | 49.3 MB/s | 0 B | 0 |

## License

Apache-2.0
