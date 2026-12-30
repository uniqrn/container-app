## Copyright and License

This image contains the official, unmodified Rust toolchain distributed by the Rust Project, including `rustc`, `cargo`, `rust-analyzer-preview`, `rustfmt-preview`, `clippy-preview`, `llvm-tools-preview`, host `rust-std` (for build scripts and proc-macros), and target standard libraries (`rust-std`) for `aarch64-unknown-linux-gnu` and `aarch64-unknown-linux-musl`.

The deprecated `rust-analysis` placeholder component (replaced by `rust-analyzer`) and `rust-docs` are excluded. When cross-compiling from `linux/amd64`, the target C linker and sysroot must be provided by the build container.

See the [original repository](https://github.com/rust-lang/rust) for the source code and its dual [Apache License 2.0](https://github.com/rust-lang/rust/blob/HEAD/LICENSE-APACHE) / [MIT License](https://github.com/rust-lang/rust/blob/HEAD/LICENSE-MIT).
