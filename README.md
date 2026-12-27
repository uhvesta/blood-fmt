# blood-fmt

A vertical-first, lossless, tuneable code formatter for the [Blood](https://github.com/anomalyco/blood) programming language — written in pure Blood with zero FFI dependencies.

## Examples

### 1. Expanding `;`-chained blocks, match arms, and long boolean conditions

**Before:**

```blood
namespace ycode;

priv fn handle(mut s: State, move action: Action, mut fx: Effect) {
    match move action {
        .Command(cmd) => { s.offer = false; if s.crumbs is .Some(_) && crumb_command(mut s, cmd, mut fx) { return }; if !pull_command(mut s, cmd, mut fx) && !(s.in_review() && s.focus is .Editor && s.palette is .None && review_command(mut s, cmd, mut fx)) { command(mut s, cmd, mut fx) } }
        .TermOpened { name, place, front } => { add_term(mut s, name, place); if front { show_term(mut s, name); note_places(mut s, mut fx) } else if place.side { s.show_side = true } else { s.show_low = true } }
        .FullPanel => s.low_full = !s.low_full
    }
}
```

**After `blood-fmt`:**

```blood
namespace ycode

priv fn handle(mut s: State, move action: Action, mut fx: Effect) {
    match move action {
        .Command(cmd) => {
            s.offer = false
            if s.crumbs is .Some(_) && crumb_command(mut s, cmd, mut fx) {
                return
            }
            if !pull_command(mut s, cmd, mut fx)
                && !(s.in_review()
                    && s.focus is .Editor
                    && s.palette is .None
                    && review_command(mut s, cmd, mut fx)) {
                command(mut s, cmd, mut fx)
            }
        }
        .TermOpened { name, place, front } => {
            add_term(mut s, name, place)
            if front {
                show_term(mut s, name)
                note_places(mut s, mut fx)
            } else if place.side {
                s.show_side = true
            } else {
                s.show_low = true
            }
        }
        .FullPanel => s.low_full = !s.low_full
    }
}
```

### 2. Struct literals: vertical for 3+ fields, compact for tiny 1–2 field values

**Before:**

```blood
pub fn metrics(a: Summary, b: Summary) -> (Pos, Summary) {
    let p = Pos { line: 0, col: 1 }
    let s = Summary { bytes: a.bytes + b.bytes, chars: a.chars + b.chars, lines: a.lines + b.lines, utf16: a.utf16 + b.utf16 }
    (p, s)
}
```

**After `blood-fmt`:**

```blood
pub fn metrics(a: Summary, b: Summary) -> (Pos, Summary) {
    let p = Pos { line: 0, col: 1 }
    let s = Summary {
        bytes: a.bytes + b.bytes
        chars: a.chars + b.chars
        lines: a.lines + b.lines
        utf16: a.utf16 + b.utf16
    }
    (p, s)
}
```

### 3. Inline `if`/`else if`/`else` vs short value expressions

**Before:**

```blood
pub fn classify(a: u64, b: u64) -> str {
    let lo = if a < b { a } else { b }
    if lo == 0 { "zero" } else if lo < 10 { "small" } else { "large" }
}
```

**After `blood-fmt`:**

```blood
pub fn classify(a: u64, b: u64) -> str {
    let lo = if a < b { a } else { b }
    if lo == 0 {
        "zero"
    } else if lo < 10 {
        "small"
    } else {
        "large"
    }
}
```

### 4. Lossless Blood syntax preservation

- Preserves every `//` and `///` comment, string interpolation (`"hi $name (${x + 1})"`), raw string (`r#"..."#`), tagged byte string (`b"Workspace"`), generic `<T>` vs comparison `<` / `>`, leading-dot `.Some(x)` vs member `.field`, and fixed-size array repeats (`[0u8; 32]`).
- Supports `// blood-fmt: off` / `// blood-fmt: on` verbatim blocks:

```blood
// blood-fmt: off
let matrix = [1, 0, 0,  0, 1, 0,  0, 0, 1]
// blood-fmt: on
```

## Performance

Optimized for O(N) formatting with SIMD newline/comment scanning, O(1) comment/newline prefix sums, zero-allocation brace classification, 128-byte bulk indent writes, and single-pass fast-path on already-formatted files (~81,000+ lines/sec on unformatted real-world Blood codebases; 265 ms for 21,585 lines / 43 files in `--release`).

## Build & Run

```sh
blood build --release -o build/blood-fmt
./build/blood-fmt [OPTIONS] [PATH...]
```

### CLI Options

```text
blood-fmt [OPTIONS] [PATH...]

Options:
  --check             Exit 1 if any file would be reformatted (do not write)
  --diff              Print unified diff of changes (do not write)
  --stdout            Write formatted output to stdout instead of modifying files
  --stdin             Read source from stdin and write formatted output to stdout
  --max-width N       Target maximum column width (default: 120)
  --indent N          Spaces per indent level (default: 4)
  --config PATH       Path to blood-fmt.toml or blood-fmt.json config file
  -h, --help          Show this help message
  -V, --version       Show version
```

## Configuration (TOML or JSON)

`blood-fmt` automatically loads `blood-fmt.toml` (preferred) or `blood-fmt.json` from the project root, or any file passed via `--config PATH`.

### `blood-fmt.toml`

```toml
# Vertical-first Blood formatting (defaults shown)
max_width = 120
indent_width = 4
max_blank_lines = 1
expand_semicolons = true
expand_multi_branch_if = true
struct_lit_multiline_fields = 3
decl_multiline_members = 2
strip_semicolons = true
trailing_comma = true
```

### `blood-fmt.json`

```json
{
  "max_width": 120,
  "indent_width": 4,
  "max_blank_lines": 1,
  "expand_semicolons": true,
  "expand_multi_branch_if": true,
  "struct_lit_multiline_fields": 3,
  "decl_multiline_members": 2,
  "strip_semicolons": true,
  "trailing_comma": true
}
```

## GitHub Action

Use `uhvesta/blood-fmt` directly in any Blood repository's CI workflow (after `setup-blood`):

```yaml
- uses: uhvesta/blood-fmt@main
  with:
    mode: check          # check | diff
    paths: .
    fail-on-diff: true   # set false for advisory diff reports in step summary
```

## Testing

```sh
blood test
blood check
blood lint
```

## License

MIT
