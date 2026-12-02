# Real-terminal pilot

The outstanding pilot requests one production event-loop fixture and one real-PTY scenario using libghostty-vt. This is test integration work, not permission to build a replacement terminal framework.

## Acceptance contract

Use injected in-memory API/player adapters or a separate fixture executable that runs the actual Ratatui/crossterm event loop. No authentication, browser data, network requests, audio device, or wall-clock-dependent fixture behavior. Fixed tracks are Alpha Signal, Beta Break, Gamma Ray, and Delta Sleep.

At 80x24, independently assert the initial view and selection, press Down and verify Beta Break, then use mode-aware mouse input to select Gamma Ray. Derive click coordinates from the shared layout contract. Resize to 42x14 and verify selected-track/view information and absence of panic. Quit normally, assert exit code zero, and verify terminal-mode restoration. Synchronize on observable state with watchdogs, never sleeps or raw unconditional mouse escape sequences.

Before trusting the test, observe failures when keyboard movement is disabled/reversed, mouse dispatch is disabled or offset by a row, and resize redraw is suppressed. Revert mutations and retain their commands/results. Expose one documented command, include required coverage in the full test entry point, and keep failure artifacts isolated from live state.

## December checkpoint

The sibling terminal tool's mouse support and Nix tooling are now committed at `0ebfcec`; the August warning about an uncommitted mouse branch is stale. Its installed doctor reports native libghostty-vt and mode-aware mouse encoding available. Optional browser/screenshot checks fail on a missing `libglib-2.0.so.0`; this does not establish that semantic libghostty snapshots are blocked.

Owner: the project agent. Next action: confirm the current reproducible tool interface and fixture boundary before changing Rust. No fixture, PTY scenario, or mutation proof has been implemented by the inbox-processing checkpoint.

The separately shipped speaker-title feature still needs interactive confirmation in the target terminals; do not confuse its unit tests with that acceptance check.
