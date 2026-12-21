# Configuration

Open the menu-bar icon → **Settings…** (or press ⌘, while LanGuard is active; opening LanGuard again from Applications, Finder or Raycast also shows Settings). Toolbar tabs: General · Interfaces · Switching · Protection · About. Settings reopens on the last tab you used.

**Usage Data** (Settings › General, release builds only): one anonymous report a day, on by default; switch it off there. What it holds: README, Privacy.

## Wired triggers

Every Ethernet-type interface is listed. **Physical adapters are on by default** (opt-out) —
any new real adapter you plug in is automatically used as a trigger. **Virtual adapters**
(bridge / VPN / VM, e.g. VMware `vmnet`, Parallels, tunnels) are **off by default** (opt-in)
and tagged `virtual`, so they can't accidentally pin Wi-Fi off forever. Tick one to opt it in.

Wi-Fi turns **off** when *any* enabled wired interface has an active link.

## Controlled Wi-Fi

Every Wi-Fi interface is listed; all are controlled by default. Untick any you don't want
LanGuard to touch.

## Adapter names

Settings › Interfaces shows the name each adapter has in System Settings › Network (from your current
network Location), then the hardware name and interface id. To use your own name, click the **pencil** next
to an adapter, or right-click it › **Rename…** (1.7.0 and later). LanGuard uses that name in this list and
in the Wi-Fi off banner only; the name in System Settings › Network never changes. **Reset to macOS Name**
brings the old name back.

## Notifications

Settings › Switching — each can be switched on or off:
- **Banner when Wi-Fi turns off** (LAN connected)
- **Banner when Wi-Fi turns back on** (LAN unplugged; if macOS refuses to turn Wi-Fi on, the banner says so)
- **Progress window while switching** (closes itself when ready) and **“Safe to unplug” alert** for Switch to Wi-Fi

macOS asks for notification permission on first launch — click **Allow** for banners to appear.

## Switch to Wi-Fi shortcut

Settings › Switching › **Shortcut**: click, then press any combination with ⌃, ⌥ or ⌘ (Esc cancels).
Default ⌃⌥⇧⌘L (⌃⌥⌘L before 1.3.1). It is global (works in every app). Pressed again while still plugged in, it goes back to LAN. See [Connection Protection](Connection-Protection).

## Menu-bar icon

Pick how the indicator looks:
- **Icon only** — `cable.connector` (LAN) / `wifi` / `pause.circle` (Off)
- **Icon + label** — icon plus `LAN` / `Wi-Fi` / `Off`
- **Label only** — text

## Auto-Toggle Wi-Fi (master switch)

In the menu, **Auto-Toggle Wi-Fi** disables all automatic action. While off, LanGuard never
changes Wi-Fi — the icon shows `Off`/`pause`.

## Open at Login

Off until you turn it on: the **Open at Login** switch is in the Welcome window and in Settings › General. A first launch never turns it on, and switching it off stays off. LanGuard uses `SMAppService`; once on, it re-registers silently if the app moves. If macOS needs your approval, Settings › General shows an **Allow in Login Items…** button (System Settings → General → Login Items).

## Welcome window

Shown on first launch (and once after updating to 1.2.0): why LanGuard exists, where the menu-bar icon is, what to do if it is hidden, and the Open at Login switch. Re-open it from Settings › About › **Welcome Guide…**.

## LanGuard Guide and What's New

The **LanGuard Guide**, a short tour, opens once after the Welcome window. Open it again from **LanGuard Guide** in the menu-bar menu, About or Settings › General; **Skip** closes it on any page. After an update with new features, a short **What's New** window shows them once. A launch at login opens nothing; the menu marks **What's New in LanGuard** as New instead.

## Dock icon

LanGuard is a menu-bar app with no Dock icon, except while Settings, About or the Welcome window is open: then it shows in the Dock and the menu bar so you can reach it.
