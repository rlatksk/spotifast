# Handover — Spotifast free-account + ad-block fork

Status as of 2026-12-19, prepared by I.R.I.S. for Justin's omp agent.

## Mission
Make Spotifast (native Rust Spotify client, no webview — Spicetify doesn't
apply) work for a **free (non-Premium) Spotify account** with **ads blocked**,
behaving like official Windows Spotify + the AdBlockee Spicetify plugin.

## Repos and branches
| Repo | Branch | State |
|---|---|---|
| `rlatksk/spotifast` (fork of `crmne/spotifast`) | `free-account-ads` | 2 commits: `dd40e3a` (all code changes) + `72f07fd` (BUILD-WINDOWS.md). Based on upstream main `8ded37c`. |
| `rlatksk/librespot` (fork of `crmne/librespot`) | `free-account` | 1 commit: `e2b08cf` — removes the `exit(1)` that killed free accounts. Spotifast's `Cargo.toml` pins this rev (`e2b08cff…`). |

Upstream remotes: `upstream` → crmne/* in both clones. Push uses HTTPS +
token (SSH publickey is rejected on this box).

## What the changes do

### librespot (`core/src/session.rs`)
`check_catalogue()` used to `exit(1)` when ProductInfo came back with a free
account type — that took the whole app down. Now it logs and continues. The
`process::exit` import was removed so the compiler proves no other exit site
remains.

### Spotifast (`Cargo.toml`)
librespot git dep repointed from `crmne/librespot` @ `4605310` to
`rlatksk/librespot` @ `e2b08cff`.

### Spotifast (`src/api/models.rs`)
- `Track.kind: String` — serde `rename = "type"`, the Web API item type
  (`"track"` / `"ad"`), `#[serde(default, deserialize_with = "null_default")]`.
- `PlayableItem::is_ad()` — true when `kind == "ad"` or URI starts with
  `spotify:ad:`. This is the single ad-detection seam everything else uses.

### Spotifast (`src/backend.rs`) — every Premium gate flipped
- `on_account_checked`: engine starts for all plans (no more free-account branch).
- `resume_engine`: dropped the `premium == Some(false)` early-return.
- `authorize_playback` and `connect_engine`: dropped the `PREMIUM_NEEDED`
  failure paths.
- `AlbumTypeLookup::enqueue`: free accounts no longer skipped.

### Spotifast (`src/app.rs`) — the AdBlockee behaviour
- `drop_ad_rows()`: `fetched.queue.retain(|item| !item.is_ad())`, called next
  to the existing `drop_queue_padding` in the `ApiResponse::Queue` handler.
- Ad-skip hook in `handle_local`: when the track changes to a `spotify:ad:`
  URI and target is Local, fires `PlayerCommand::Next` immediately — the ad
  is skipped instead of heard.

### Docs
README, `docs/_guide/what-is-spotifast.md`, `docs/_reference/what-spotify-allows.md`
updated: "playback needs Premium" replaced with the free-account story.

## Verified vs. unverified
**Verified**
- Baseline `cargo check --no-default-features` green on Linux (3m 28s) before
  the changes.
- librespot commit compiles (its own check passed before the commit).
- All code above is committed and pushed.

**NOT verified — the open item**
- The full `cargo test` on the patched tree was killed twice by server
  crashes on the dev box and never finished. Re-run was in flight as of
  handover (`proc_4781e4edc5e2` on the dev box; if lost, just re-run
  `cargo test --no-default-features`).
- No audio/DISPLAY on the dev box → nothing was ever *played*. The real
  acceptance test is on Justin's PC: free account signs in, plays, ads are
  neither heard nor queued.

## Known risks / pitfalls
1. **Ad URI format.** Whether librespot's connect layer surfaces ads as
   `spotify:ad:` tracks or consumes them internally was never conclusively
   proven from code reading. If ads still get heard, log the actual track URI
   of the ad and adjust `is_ad()` in `src/api/models.rs`.
2. **Client ID registration** (docs say Spotify may want Premium on the
   account that registers the app). If the free account is rejected at
   developer.spotify.com, that's the one outside hurdle — register with
   another account or wait for Premium.
3. **Built-in player only.** The free-account fix lives in librespot. If
   Spotifast offers a choice between Soloist and the built-in player at
   sign-in, choose **built-in** — Soloist is a separate binary, unpatched.
4. **Windows build**: needs VS 2022 Build Tools (MSVC). With
   `--no-default-features` nothing else is required (no CMake/vcpkg/libclang).
   Full steps: `BUILD-WINDOWS.md`.
5. **Dev box quirks** (only if rebuilding on the Linux dev box): 2-core/2GB,
   build env via `source ~/local/env.sh` (rootless pkgconf + libspa/pipewire +
   libclang 21 under `~/local/root`); `cargo check` and `cargo test` contend
   on the same target lock — never run both at once.

## Suggested next steps for the agent
1. `cargo build --release --no-default-features` on Windows; fix any MSVC/
   linker complaints (VS Build Tools, restart terminal).
2. Sign in with the free account, pick the built-in player, play something.
3. Confirm: no ad heard, no ad row in the queue. If either fails, capture the
   ad's URI and fix `is_ad()`.
4. Optional polish: open a PR `crmne/spotifast` ← `free-account-ads` (and the
   librespot PR) upstream; the fork's diff is small (68 insertions, 59 deletions
   on the app side).