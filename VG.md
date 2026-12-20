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
3. **A device refuses remote control over the relay** (`relay.accept_control`, default `false`). Upstream answers
   every group member's launch, kill, resume, config, relay-off, term, transcript, events and subscription RPCs, so
   the group token can start an agent as the receiving user. With the default, every one of them is refused before
   its handler runs, with an explicit error (`remote control refused by this device (relay.accept_control=false)`)
   and a `relay.control_refused` log line. The one exception is the catch-up backfill query, matched byte for byte,
   so missed messages are still recovered. The device advertises `["events"]`. The key is file-only (`[relay]` in
   the config file; the environment and a remote `config_set` cannot change it), and an invalid value means refuse.
   `true` restores upstream behaviour. Messaging, replies and remote presence are unaffected. A refused
   `hcom events --remote-fetch` and `hcom relay off --all` no longer reach such a device; a local `hcom relay off` does.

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
