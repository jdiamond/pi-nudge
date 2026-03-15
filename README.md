# pi-nudge

Native terminal notifications for [pi](https://github.com/badlogic/pi-mono), with focus-aware suppression.

When pi finishes a turn and you're not looking at the terminal, pi-nudge sends a native notification. When the terminal is focused, notifications are suppressed.

## Install

```
pi install pi-nudge
```

## Requirements

Focus-aware suppression requires a version of pi with terminal focus tracking support. Without it, notifications fire on every agent turn (with a one-time info message).

Supported terminals for notifications:
- **Ghostty**, **WezTerm**, **rxvt-unicode** (OSC 777)
- **iTerm2** (OSC 9)
- **Kitty** (OSC 99)
- **tmux** (passthrough wrapper)

## Inter-extension API

Other extensions can trigger notifications via the shared event bus:

```typescript
pi.events.emit("nudge", { title: "Pi", body: "Needs your approval" });
```

The `nudge` event always sends a notification regardless of focus state. The emitting extension should check focus itself if suppression is desired:

```typescript
if (!ctx.ui.isTerminalFocused?.()) {
  pi.events.emit("nudge", { title: "Pi", body: "Needs your approval" });
}
```

## License

MIT
