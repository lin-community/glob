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
- **Batch Filtering & Filesystem Discovery**: pre-compiled `Pattern.Compile`, `Filter(pattern, paths)`, and `FindInDir(rootDir, pattern)` / `FindFilesInDir(rootDir, pattern)` with prefix pruning and sorted relative `/` results.
- **Structured Error Handling**: all fallible APIs return `! GlobError` with typed `GlobErrorKind` (`InvalidInput`, `Parse`, `LimitExceeded`, `Io`).

## Installation

```toml
[dependencies]
"lin-community/glob" = "None0.2.1"
```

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

## License

Apache-2.0
