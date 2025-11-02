# WASM SDK - Rust Implementation

This is the main Rust implementation of the WASM SDK, providing a WASI Preview 2 compatible runtime for the Rust community.

## Features

- WASI Preview 2 compatibility
- Component model support
- Async runtime with Tokio
- Comprehensive error handling

## Dependencies

- `wasmtime` - WebAssembly runtime
- `wasmtime-wasi` - WASI implementation
- `anyhow` - Error handling
- `tokio` - Async runtime

## Usage

```rust
use wasm_sdk_core::WasmRuntime;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let runtime = WasmRuntime::new().await?;
    // Use the runtime...
    Ok(())
}
```

## Building

```bash
cargo build
```

## Testing

```bash
cargo test
```

## Examples

See the `examples/` directory for usage examples.