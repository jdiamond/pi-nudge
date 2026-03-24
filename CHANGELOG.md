# Changelog

## [Unreleased]

### Added

- Title bar indicator (`π ❗`) when unfocused and attention needed
- Clears indicator when terminal regains focus (requires `terminal_focus` event from pi fork)

## [1.0.0] - 2026-03-15

### Added

- Native terminal notifications when pi finishes a turn
- Terminal detection: Ghostty and iTerm2 (OSC 9), Kitty (OSC 99), WezTerm/rxvt-unicode (OSC 777)
- tmux passthrough support
- Inter-extension API via `pi.events.emit("nudge", { title, body })`

### Notes

- Optional support for `ctx.ui.isTerminalFocused()` when running against a private pi fork that exposes it
- Without that method, notifications still fire normally
- In testing, Ghostty appears to suppress notifications sent from the currently focused tab, though we could not find documentation for that behavior
