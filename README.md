# Kusava

Kusava is a lightweight Linux game launcher for Chinese anime games, built on [Elysiae](https://github.com/elysiae-project/elysiae). Terminal UI by default, headless CLI when you pass a subcommand.

Supports:

- bh3
- hk4e
- hkrpg
- nap

## Features

- Download, update, verify, and launch games through Phlogiston
- Resume interrupted downloads
- Pre-download version patches before release
- Manage multiple voice-over language packs per game
- Auto-install Phlogiston, the Elysiae project's Proton-compatible runtime

## Usage

### TUI mode

```sh
kusava
```

Tab between games, trigger downloads/updates, watch progress, launch. Background images render in-terminal via Unicode quadrant blocks. Settings view manages VO languages and uninstalls.

### CLI mode

```sh
kusava download hk4e --path ~/Games/genshin
kusava update hkrpg
kusava launch hk4e
kusava verify nap
kusava resume hk4e
kusava preinstall hkrpg
kusava apply-preinstall hkrpg
kusava check-update hk4e
```

`--lang` accepts: `en-us`, `ja-jp`, `zh-cn`, `zh-tw`, `ko-kr`. Multiple VO packs supported.

## Build

Requires Rust 1.92.0+.

```sh
cargo build --release
```

The release profile strips symbols and enables LTO. Output binary lands in `target/release/kusava`.

## Configuration

Lives at `~/.config/elysiae-tui/config.json` for compatibility with existing installations. Created on first run.

```json
{
  "version": 1,
  "selected_game": "hk4e",
  "auto_update": true,
  "games": {
    "hk4e": {
      "vo_langs": ["en-us", "ja-jp"],
      "install_path": "/home/user/.local/share/elysiae-tui/games/hk4e"
    }
  },
  "installed_components": {
    "proton": "11-0"
  }
}
```

Data remains in `~/.local/share/elysiae-tui/` (logs, state, components, game installs) to preserve existing installations. Cached backgrounds and quadrant data remain in `~/.cache/elysiae-tui/`.

Corrupt configs get renamed to `config.json.corrupted-{timestamp}` and replaced with defaults.

## Project layout

```
src/
├── main.rs          Entry point, logging, CLI-vs-TUI dispatch
├── cli.rs           clap definitions, headless command execution
├── app.rs           Central state: active download, modals, progress routing
├── config.rs        XDG paths, config load/save, backward-compat deserialization
├── game.rs          GameId enum, display names, exe paths
├── operations.rs    Wraps irmin for download/update/verify
├── state.rs         DownloadState persistence for resume (JSON, atomic writes)
├── components.rs    Phlogiston download/extraction and architecture checks
├── launcher.rs      Game launch via Phlogiston, env vars, log streaming
├── backgrounds.rs   Background image fetch + caching
├── quadrant.rs      Unicode quadrant-block image encoding/rendering
├── webp_fast.rs     Scaled webp decode via libwebp for fast previews
├── transition.rs    Ripple-fade animation between backgrounds
├── postinstall.rs   Plugin and channel SDK install after game ops
├── http.rs          Shared HTTP client
├── atomic.rs        Atomic file writes, safe dir removal, corrupt preservation
├── signal.rs        SIGINT/SIGTERM shutdown, second signal force-exits
├── ui.rs            TUI rendering: tabs, panels, overlays, settings
└── tui/
    ├── mod.rs       Event loop, background task spawning
    ├── guard.rs     TerminalGuard RAII, panic hook
    ├── input.rs     Key dispatch
    └── actions.rs   Download/update/launch/uninstall orchestration
```

## Key dependencies

| Crate | Role |
|-------|------|
| [irmin](https://github.com/elysiae-project/irmin) | Sophon protocol download engine |
| ratatui + crossterm | Terminal UI |
| tokio | Async runtime |
| reqwest | HTTP |
| clap | CLI parsing |
| image | Background decoding/resize |

## Tests

```sh
cargo test
```

Integration tests cover CLI arg parsing. Config roundtrips are property-tested with proptest. Backward-compat deserialization is tested against legacy and corrupt config inputs.

## Notes

- One download runs at a time. Components auto-install before game operations.
- Downloads are resumable. State files track manifest hash + completed chunks. If upstream changes, stale progress is discarded.
- The TUI event loop ticks on a ~33 ms poll. Progress arrives via mpsc channels. Child process stdout/stderr streams into the log view.
- Phlogiston binaries are verified against host architecture by reading ELF headers.
