# Terminal client (`prism-tui`)

```
▲ Prism v1.2.3                              ● 1 running · 372.6 MB live
 2 profiles · 1 running · / to filter

▸ M  Main Cursor [BUILT-IN]  ● Running · PID 12214 · ~/code/agents · 372.6 MB / 16 GB limit
     Memory ████░░░░░░
   M  Mojo Layers  ○ Idle · 16 GB limit
     Memory ░░░░░░░░░░

 CPU 12% · RAM 372.6 MB / 34.4 GB · 2 profiles
 / filter · enter launch · x stop · n new · d delete · R rescan · q quit
```

| Key | Action |
|-----|--------|
| `↑↓` / `k j` | Move selection |
| `/` then type | Filter (`esc` clears) |
| `enter` | Launch (new window when already running) |
| `x` | Stop the selected profile |
| `n` | New profile (`tab` moves fields, `enter` advances/saves, `esc` cancels) |
| `d d` | Delete — press twice; the folder moves to `.trash/` |
| `R` | Rescan profiles from disk |
| `q` / `ctrl+c` | Quit |

Notes:

- Every number is measured live (process RSS, kernel CPU). CPU shows `—`
  until the second sample; RAM shows `—` when unreadable.
- Window counts are intentionally absent: there is no honest cross-platform
  way to count another app's windows from a terminal (notably on Wayland).
- New profiles get the same per-profile title bar color as the GUI apps.
