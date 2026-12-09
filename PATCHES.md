# ShareX copy of longbridge/gpui-kit

Copy of [longbridge/gpui-kit](https://github.com/longbridge/gpui-kit), kept by the ShareX team for the ShareX Rust rewrite ([ShareX/ShareX-Rust](https://github.com/ShareX/ShareX-Rust)). It is a copy, not a GitHub fork. It was planned to stay private until ShareX-Rust is public, but GitHub showed it as
public on 10 December 2026.

| Branch | What it is |
|---|---|
| `main` | Upstream's `main` as of the copy. Not synced since (see below) |
| `sharex` (default) | Tag `v0.13.0` (`24bbe05a`), the version ShareX uses (crates `gpui-kit`, `gpui-component` and `gpui-base` 0.13.0), plus our patches listed below |

ShareX-Rust builds GPUI Kit from crates.io, so this branch is for debugging and preparing patches, and a fix here reaches ShareX only after a ShareX-Rust PR points the dependency at it.

## Patches

**No code patches yet** (checked 10 December 2026). Apart from upstream `v0.13.0`, the `sharex` branch changes only this
file and a note at the top of `README.md`. To check: `git diff --stat v0.13.0 sharex`.

Each patch is one commit on `sharex` and gets a row here: what it fixes, why, and whether it has been offered upstream.

| Commit | What and why | Upstream |
|---|---|---|

## Reading the source while debugging ShareX

ShareX-Rust builds the published crates, so this branch must stay at the tag it pins. Check out `sharex` next to the
ShareX-Rust checkout (`../gpui-kit`). The steps to build ShareX against this source are in ShareX-Rust's
`docs/rust/DEVELOPMENT.md`, section "GPUI Kit source".

## Syncing with upstream

Merge the new tag into `sharex` when ShareX-Rust moves to it. Do not rebase: that would need a force-push.

```bash
git fetch --tags upstream     # upstream = https://github.com/longbridge/gpui-kit.git
git switch sharex && git merge --no-ff <new tag>
git push origin sharex
```

Pushing `main` or a `v*` tag here would start upstream's build and release workflows (`.github/workflows`), which do not
check which repository they run in. Turn them off first if `main` or the tags have to be mirrored.

## Sending a patch upstream

GitHub only accepts a pull request from a fork of the upstream repository. Rebase the patch onto upstream's `main`, push it to a public fork (`ShareX/gpui-kit` once this copy becomes a real fork at launch, or a personal fork before then) and open the pull request there. Follow upstream's contribution rules, including any contributor licence agreement.
