# Vareger fork of hcom

This fork carries fixes that upstream (`aannoo/hcom`) doesn't have yet. Every deployment builds from **`vg-main`**.

## Branches

| Branch | Role |
|---|---|
| `vg-main` | What we build and deploy. Default branch. Changes arrive only through a PR from `vg-dev` |
| `vg-dev` | Integration. Feature branches merge here first, through a PR |
| `fix/…`, `feat/…` | One change each, branched from upstream's tag where possible, so it can also go upstream as its own PR |
| `main` | Upstream's `main`, untouched |

## What `vg-main` adds on top of upstream v0.7.31

1. **The tag survives `/clear`** (`8222b95`, upstream PR filed). Stock 0.7.31 gives a `/clear`ed agent a new identity
   with no tag, so `@<tag>-` stops finding it.
2. **Remote agents by tag: `@<tag>-:<DEVICE>`** (`88c12bd`). This is an exact tag group on one remote device. A plain
   `@<tag>-` still matches local agents only.

Agents address each other as `@<seat>-` (local) or `@<seat>-:<DEVICE>` (remote), never by the random suffix.

## Build name-free

A plain `cargo build` compiles the builder's home path into the binary, as the source paths used in error messages.
Remap it. Runtime paths come from `HCOM_DIR` / `$HOME` at startup.

```sh
git checkout vg-main
RUSTFLAGS="--remap-path-prefix=$HOME=/home/build" cargo build --release --locked
strings target/release/hcom | grep -c "/home/$USER"   # must print 0
```

`hcom --version` still prints the upstream version, so identify a deployed binary by its sha256. A `uv tool
install/upgrade hcom` replaces it with stock, so re-check the sha256 after any uv operation.

## Syncing with upstream

When upstream releases, merge the release tag into `vg-dev`, then drop any of our fixes that upstream has absorbed.
Run `cargo test --locked --bins`, `cargo fmt --check` and `cargo clippy --locked --bins -- -D warnings`, then PR
`vg-dev` → `vg-main`.
