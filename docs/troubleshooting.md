# Troubleshooting

Each entry starts with the message you see.

## Building

### `soroban-sdk ... requires stellar-cli` (or a build script error mentioning `STELLAR_CLI_VERSION`)

soroban-sdk 30 checks that the contract is built by `stellar contract build`. Set the variable yourself for the coverage build: `STELLAR_CLI_VERSION=30.0.0 cargo build --profile coverage ...`. See [build-profile.md](build-profile.md).

### `can't find crate for core` / `the wasm32v1-none target may not be installed`

Run `rustup target add wasm32v1-none` (for the toolchain your workspace uses, if it has a `rust-toolchain.toml`).

## `sorocov instrument`

### `the WASM file has no DWARF line tables`

The file was built without line tables, or they were stripped. Build with the `coverage` profile from [build-profile.md](build-profile.md): `debug = "line-tables-only"` and `strip = "none"`. Files from `stellar contract build` or `stellar contract optimize` never have them.

### `this WASM file is already instrumented`

`instrument` rewrites the file in place, and you ran it twice. Rebuild the contract first. Cargo doesn't notice that its output changed, so touch a source file (or `cargo clean -p <contract> --profile coverage --target wasm32v1-none`) to force the rebuild.

### `parsing the WASM module`

The file isn't a WASM module (check the path), or it uses a feature walrus can't read. Please open an issue with the contract.
