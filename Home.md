# LanGuard Wiki

🛡️ **LanGuard** turns Wi-Fi **off when a wired LAN link is up** and back **on when you unplug** —
wake-aware, per-interface. Optional **connection protection** keeps running connections alive when you
switch between LAN and Wi-Fi.

**Requirements:** macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary).

## Pages

- **[Installation](Installation)** — Homebrew (`brew install --cask roypadina/tap/languard`) or build from source.
- **[Configuration](Configuration)** — wired triggers, controlled Wi-Fi, virtual adapters, icon styles, notifications, login item.
- **[How It Works](How-It-Works)** — the edge-based engine, wake handling, and architecture.
- **[Connection Protection](Connection-Protection)** — survive unplugging: Switch to Wi-Fi, safety guardian, panic.
- **[FAQ](FAQ)** — common questions and troubleshooting.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## Quick links

- Source & issues: https://github.com/roypadina/LanGuard
- Contributing: [CONTRIBUTING.md](https://github.com/roypadina/LanGuard/blob/main/CONTRIBUTING.md)
- License: MIT

## Support

If LanGuard keeps your Wi-Fi and wired connection from fighting each other, you can support its development — it's optional and always appreciated.

Once in a while, LanGuard asks too. A small receipt card shows up about 10 seconds after LanGuard turned Wi-Fi off because you plugged in the LAN. It only appears after more than 24 automatic switches (both directions count), and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. If another switch starts while the card is still open, it closes and counts as a snooze. Left unanswered, it fades after 5 minutes and counts as a snooze too. It never shows while you are away, while your microphone is in use, or while Settings or the welcome window is open, and it never takes keyboard focus.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
