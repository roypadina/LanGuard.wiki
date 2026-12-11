# FAQ

### Wi-Fi turned off and won't come back on while I'm docked

That's by design — you're on a wired link. Unplug and it returns. If you want Wi-Fi on *while*
docked, just turn it on manually; LanGuard respects that until your next unplug/replug. Or use
the **Auto-Toggle Wi-Fi** master switch to pause LanGuard entirely.

### My VM keeps Wi-Fi off even with no cable

A virtual adapter (e.g. VMware `vmnet`) was being treated as a wired link. LanGuard now flags
virtual adapters and **ignores them by default** — make sure it isn't ticked under
Settings → Interfaces (virtual rows are tagged `virtual`).

### I get no notifications

macOS notification permission is required. Approve it under **System Settings → Notifications →
LanGuard**, and make sure the banners are on in Settings › Switching (**Banner when Wi-Fi turns off** / **Banner when Wi-Fi turns back on**).

### Does it need admin / sudo?

Not for the core feature: Wi-Fi power uses CoreWLAN and link state uses SystemConfiguration — both run as your user. Only the optional [Connection Protection](Connection-Protection) installs a root helper (one admin password).

### It didn't start at login

**Open at Login** is off until you turn it on (Welcome window or Settings › General). If you turned it on and then moved the app, LanGuard re-registers the login item for the new location on its next launch. If macOS shows it as "needs approval", click **Allow in Login Items…** in Settings › General, or enable it under
**System Settings → General → Login Items**.

### I can't find the menu-bar icon

Open LanGuard again from Applications, Finder or Raycast: it opens Settings. The Welcome window (Settings › About › **Welcome Guide…**) explains where the icon is and what to do when it is hidden.

### Why is the app not sandboxed?

Toggling Wi-Fi power and managing the login item aren't possible under the App Sandbox.
LanGuard's only network connections are the daily update check, one anonymous usage report a day (switch it off in Settings › General › Usage Data) and a bug report or feature request when you send one; see the README, Privacy. It requests no special privileges.

### Which macOS versions?

macOS 14 (Sonoma) or later, on Apple Silicon and Intel (universal binary).
