# rust-pre-commit-checks

Rust checks for <http://pre-commit.com/>

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Usage](#usage)
- [Dependencies](#dependencies)
- [Workspaces](#workspaces)
- [Hooks](#hooks)
  - [cargo-audit](#cargo-audit)
  - [cargo-check](#cargo-check)
  - [cargo-clippy](#cargo-clippy)
  - [cargo-fmt](#cargo-fmt)
  - [cargo-llvm-cov](#cargo-llvm-cov)
  - [cargo-test](#cargo-test)
  - [check-tag-version](#check-tag-version)
- [License](#license)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Usage

Make sure `pre-commit` is [installed](https://pre-commit.com#install).

Create a blank configuration file at the root of your repository, if needed:

```console
touch .pre-commit-config.yaml
```

Add a new `repo` entry in your configuration file:

```yaml
repos:
  - repo: https://github.com/tobinjt/rust-pre-commit-checks
    rev: v1.0.0
    hooks:
      # See below for hook documentation, in particular the binaries you need
      # to install for each hook.
      - id: cargo-audit
      - id: cargo-check
      - id: cargo-clippy
      - id: cargo-fmt
      - id: cargo-llvm-cov
      - id: cargo-test
      - id: check-tag-version
```

Install the `pre-commit` script:

```console
pre-commit install --install-hooks
```

If you're using `cargo-audit` or `check-tag-version` you'll also need to run:

```console
pre-commit install --hook-type pre-push
```

## Dependencies

You need to install the tools used for each hook and ensure they're in `$PATH`
for the checks to work. The required tool and brief installation instructions,
if any, is documented below beside each hook.

## Workspaces

I haven't used
[cargo workspaces](https://doc.rust-lang.org/book/ch14-03-cargo-workspaces.html)
so these hooks don't support them because I have no way to test the config. PRs
adding workspaces support are welcome.

## Hooks

### cargo-audit

Runs [cargo audit](https://crates.io/crates/cargo-audit) as a *pre-push* hook,
not as a *pre-commit* hook.

Install with:

```shell
cargo +stable install audit --locked
```

### cargo-check

Runs [cargo check](https://doc.rust-lang.org/cargo/commands/cargo-check.html).
`cargo check` should be installed by default with your Rust installation.

### cargo-clippy

Runs [cargo clippy](https://doc.rust-lang.org/clippy/usage.html). The default
`args` passed are `--deny warnings` to fail on warnings.

Install with:

```shell
rustup component add clippy
```

### cargo-fmt

Runs [cargo fmt](https://github.com/rust-lang/rustfmt). `cargo fmt` should be
installed by default with your Rust installation.

### cargo-llvm-cov

Runs [cargo llvm-cov test](https://github.com/taiki-e/cargo-llvm-cov). The
default `args` passed are `--quiet` to reduce output; consider using
`--fail-uncovered-lines=X` and `--fail-uncovered-functions=X` to require high
test coverage.

Install with (see
<https://github.com/taiki-e/cargo-llvm-cov?tab=readme-ov-file#from-source>). :

```shell
cargo +stable install cargo-llvm-cov --locked
```

Configure with:

```yaml
repos:
  - repo: https://github.com/tobinjt/rust-pre-commit-checks
    rev: v1.0.0
    hooks:
      - id: cargo-llvm-cov
        args: [--fail-uncovered-lines=5, --fail-uncovered-functions=1, --quiet, 
              --show-missing-lines]
```

### cargo-test

Runs [cargo test](https://doc.rust-lang.org/cargo/commands/cargo-test.html).
`cargo test` should be installed by default with your Rust installation.

### check-tag-version

This runs on *push*, not on *commit*. If a Git tag is being pushed, and it
doesn't match the `version` in `Cargo.toml`, this check fails. The intent is to
prevent mismatches between the two, because you generally want them to be in
sync.

You might want to consider using <https://github.com/crate-ci/cargo-release> to
streamline the release process, but the author doesn't have any experience with
that tooling.

## License

Apache 2.0; see [`LICENSE`](LICENSE) for details.
