# Changelog

## [1.0.0] - 2026-03-15

### Added

- Native terminal notifications when pi finishes a turn and the terminal is unfocused
- Focus-aware suppression via `isTerminalFocused()` (requires pi with terminal focus tracking)
- Graceful fallback when focus tracking is unavailable (notifications always fire, with info message)
- Terminal detection: Ghostty, iTerm2 (OSC 9), Kitty (OSC 99), WezTerm/rxvt-unicode (OSC 777)
- tmux passthrough support
- Inter-extension API via `pi.events.emit("nudge", { title, body })`
