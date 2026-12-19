# TeaLang Compiler Coursework

Two Rust compiler snapshots covering type inference, IR generation and AArch64 code generation.

## Compiler snapshots

These two course submissions build on the [TeaLang compiler](https://github.com/tea-compiler/teac). They are published separately from the [original course fork](https://github.com/FrAnK134534/teac) to preserve the existing branches.

| Directory | Version | Focus |
| --- | --- | --- |
| `lab2/` | Local branch at `d44ebe7` | Front end and experimental return-type inference |
| `lab4/` | Working tree based on `82e3159` | IR, AArch64 code generation, register allocation and integer remainder tests |

The Lab 4 snapshot includes staged and unstaged source changes as well as the added tests in `tests/int_mod/`. The two directories are independent Rust crates.

## Local checks

With a Rust toolchain and Cargo installed, run `cargo check --locked` in the directory of interest. Some integration tests also need a C compiler, LLVM tools or an AArch64 execution environment. Inspect the crate's test harness before running those tests.

The original course handouts, personal reports, compressed submissions and Rust build directories are excluded. Test inputs and expected outputs are preserved.
