# Build Spotifast (free-account fork) on Windows

Fork of crmne/spotifast with two changes: free accounts can play (librespot
no longer exits) and Spotify's ads are skipped + filtered from the queue
(the built-in AdBlockee).

## What you need
- Rust toolchain 1.98+ (rustup — the repo pins 1.98.0 via rust-toolchain.toml)
- Visual Studio 2022 Build Tools (MSVC) — rustup's MSVC toolchain needs it
- NOTHING else if you build with `--no-default-features` (that drops MilkDrop,
  which is the only thing that needs CMake/LLVM/vcpkg)

## Steps

1. Install Rust (skip if already installed):
   ```powershell
   winget install Rustlang.Rustup
   # then restart the terminal
   ```

2. Clone the fork and check out the branch:
   ```powershell
   git clone https://github.com/rlatksk/spotifast.git
   cd spotifast
   git checkout free-account-ads
   ```

3. Build (fast path — no MilkDrop, no C++ toolchain):
   ```powershell
   cargo build --release --no-default-features
   ```
   Binary: `target\release\spotifast.exe`

   Optional: if VS 2022 + CMake + LLVM + vcpkg are already set up, drop
   `--no-default-features` to include MilkDrop visualizers.

4. One-time Spotify setup (Client ID):
   - Open https://developer.spotify.com/dashboard, Create app.
   - Redirect URI (exact): `http://127.0.0.1:8989/login`
   - Tick **Web API**, save, copy the Client ID.
   - Note: docs say registration may want Premium on the registering
     account; if it rejects the free account, that's the one hurdle.

5. Run and sign in:
   ```powershell
   .\target\release\spotifast.exe
   ```
   - Paste the Client ID, press **Sign in with Spotify**, approve.
   - When asked which player to use: choose **Use the built-in player**
     (librespot). That's the one this fork patched — Soloist is a
     separate binary and not covered by the free-account fix.

6. The acceptance test:
   - Play something on your free account.
   - Ads must NOT be heard: an ad that starts is skipped immediately, and
     ad rows are filtered out of the queue / "Playing next".
   - If an ad is heard instead, the connect layer surfaced it under a
     different URI scheme — check `PlayableItem::is_ad()` in
     `src/api/models.rs` and the engine's track URI for the ad format.

## Notes for the agent
- Branch `free-account-ads` is based on upstream main (8ded37c).
- librespot dep points at https://github.com/rlatksk/librespot rev
  e2b08cff (branch `free-account`) — that's where the exit(1) fix lives.
- Windows audio: rodio/WASAPI, no extra system deps needed for the
  `--no-default-features` build.
- If `cargo build` complains about MSVC: install "Desktop development with
  C++" in VS Build Tools, restart terminal.