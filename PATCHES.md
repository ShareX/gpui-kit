# ShareX copy of longbridge/gpui-kit

Private copy of [longbridge/gpui-kit](https://github.com/longbridge/gpui-kit), kept by the ShareX team for the ShareX Rust rewrite ([ShareX/ShareX-Rust](https://github.com/ShareX/ShareX-Rust)). It is a copy, not a GitHub fork, so it stays private until ShareX-Rust is public.

| Branch | What it is |
|---|---|
| `main` | Upstream's `main` as of the copy. Updated only when we sync |
| `sharex` (default) | Tag `v0.10.0` (`f697c313`), the version ShareX uses (crates `gpui-kit`, `gpui-component` and `gpui-base` 0.10.0), plus our patches listed below |

## Patches

None yet. Each patch is one commit on `sharex` and gets a row here: what it fixes, why, and whether it has been offered upstream.

| Commit | What and why | Upstream |
|---|---|---|

## Syncing with upstream

```bash
git fetch upstream            # upstream = https://github.com/longbridge/gpui-kit.git
git push origin upstream/main:main
git switch sharex && git rebase <new pin>   # only when ShareX-Rust moves to a newer version
```

## Sending a patch upstream

GitHub only accepts a pull request from a fork of the upstream repository. Rebase the patch onto upstream's `main`, push it to a public fork (`ShareX/gpui-kit` once this copy becomes a real fork at launch, or a personal fork before then) and open the pull request there. Follow upstream's contribution rules, including any contributor licence agreement.
