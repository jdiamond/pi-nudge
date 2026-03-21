# pi-nudge

Native terminal notifications for [pi](https://github.com/badlogic/pi-mono).

When pi finishes a turn, pi-nudge sends a native terminal notification.

## Install

```
pi install pi-nudge
```

## Notes

Supported terminals for notifications:
- **Ghostty**, **iTerm2** (OSC 9)
- **Kitty** (OSC 99)
- **WezTerm**, **rxvt-unicode** (OSC 777)
- **tmux** (passthrough wrapper)

### Focus Detection

pi-nudge can use `ctx.ui.isTerminalFocused()` to suppress notifications when the terminal already has focus. This method is from an unpublished fork of pi and is not available in stock pi — using it is opt-in.

#### Why focus detection matters

Testing on **Tahoe (macOS 26)** with Ghostty and the following test command:

```bash
sleep 2 && printf '\033]9;Test notification\007'
```

Results with different macOS notification alert styles:

| Alert Style | Terminal Focused | Terminal Not Focused |
|--------------|------------------|----------------------|
| Temporary | Never seen | Visible ~5 sec, auto-dismisses |
| Persistent | Visible 2-3 sec, no sound, auto-dismisses | Visible with sound, stays until terminal regains focus |

macOS auto-dismisses notifications when the sending app has focus. However, even in Persistent mode, there's still a brief flash (2-3 seconds) before dismissal. That's distracting noise when you're already looking at the app that just finished.

Focus detection lets pi-nudge skip sending notifications entirely when focused — no flash to ignore. It also enables use cases like changing the tab title to show a "waiting" indicator, providing a persistent reminder without the noise of persistent notifications.

(TODO: retest on Sequoia)

## Inter-extension API

Other extensions can trigger notifications via the shared event bus:

```typescript
pi.events.emit("nudge", { title: "Pi", body: "Needs your approval" });
```

If `ctx.ui.isTerminalFocused()` is available, `pi-nudge` will use it for these event-driven notifications too.

An emitting extension can still check focus itself if it wants to avoid emitting the event in the first place:

```typescript
if (!ctx.ui.isTerminalFocused?.()) {
  pi.events.emit("nudge", { title: "Pi", body: "Needs your approval" });
}
```

That method is not part of stock pi, and Ghostty users may not need it.

## License

MIT
