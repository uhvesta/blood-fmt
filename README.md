# blood-fmt

A vertical-first, lossless code formatter for the [Blood](https://github.com/anomalyco/blood) programming language — written in pure Blood with zero FFI dependencies.

## Why vertical-first?

Blood's syntax permits semicolon-chained statements, inline `if`/`else if`/`else` chains, and single-line multi-field struct literals, which makes it easy for lines to grow horizontally dense and hard to scan. `blood-fmt` embraces vertical clarity:

- **Expands `;`-chained blocks** onto separate vertical lines and strips redundant legacy semicolons (including `namespace foo;` -> `namespace foo`).
- **Expands multi-branch `if`/`else if`/`else` and statement-level `if` blocks** vertically while keeping tiny value expressions (`let m = if a < b { a } else { b }`) compact.
- **Expands dense match arms** and multi-statement closure blocks cleanly.
- **Expands struct literals with 3+ fields** (or exceeding `max_width`) onto one field per line, while keeping 1–2 field literals compact.
- **Wraps wide parameter lists, argument lists, arrays, and boolean chains (`&&`, `||`, `??`)** at a 120-column budget (tuneable via `blood-fmt.json` or `--max-width`).
- **Lossless and idempotent**: preserves every `//` and `///` comment, string interpolation (`"${expr}"`), raw string (`r#"..."#`), tagged string (`b"..."`), array repeat (`[0; 32]`), and `// blood-fmt: off` / `// blood-fmt: on` verbatim regions.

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
  --config PATH       Path to blood-fmt.json config file
  -h, --help          Show this help message
  -V, --version       Show version
```

### Configuration (`blood-fmt.json`)

Place a `blood-fmt.json` in your project root (or pass `--config PATH`):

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

### Escape hatch

```blood
// blood-fmt: off
let matrix = [1, 0, 0,  0, 1, 0,  0, 0, 1]
// blood-fmt: on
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
