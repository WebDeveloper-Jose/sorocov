# The coverage build profile

sorocov needs a build of your contract that keeps line tables and isn't optimized. Add this to the workspace `Cargo.toml`:

```toml
[profile.coverage]
inherits = "release"
opt-level = 0
lto = false
debug = "line-tables-only"
strip = "none"
```

| Setting | Why |
|---|---|
| `inherits = "release"` | Keeps everything else from your release profile (`panic = "abort"`, `overflow-checks`, `codegen-units`), so the contract behaves like the one you deploy. |
| `opt-level = 0` | At `"z"` or `"s"`, the optimizer merges blocks that look alike. Two `return Err(...)` lines can become one block, and a test that hits one marks both covered. See [limitations.md](limitations.md). |
| `lto = false` | Link-time optimization merges and inlines across crates for the same effect. |
| `debug = "line-tables-only"` | sorocov maps instructions to lines through the DWARF line tables. Full debug info works too but makes the file much bigger. Without line tables, `sorocov instrument` stops with an error pointing here. |
| `strip = "none"` | Release profiles often strip debug info, which removes the line tables. |

The coverage WASM is bigger and slower than the release build. Use it only for coverage runs: don't deploy it, and don't use it for budget or event-count assertions.
