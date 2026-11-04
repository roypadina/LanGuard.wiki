# Connection Protection (optional, since 1.1.0)

**Problem:** a TCP connection is tied to the IP address it was opened from. Unplugging the LAN (or
pulling a dock) removes that address, so every connection opened over the LAN dies — long downloads,
SSH, streaming API responses (e.g. AI coding agents). Changing which interface macOS prefers doesn't
help: already-open connections stay on the old address.

**What LanGuard does:** traffic uses a **stable address** (a free address at the top of your subnet)
that LanGuard moves between LAN and Wi-Fi. Connections keep their address, so they survive the switch.
Your normal DHCP addresses, DNS and VPN routes are never touched.

## Turn it on
1. Settings › **Protection** › **Install helper…** (one admin password). This installs a root helper,
   a guardian LaunchDaemon and a sudo rule for that helper only. After an update that changes the
   helper, the status reads "helper update needed": click **Update helper…** there (admin password once).
2. Switch on **Protect connections**.
3. It activates on networks where LAN and Wi-Fi are both connected to the same router (learned
   automatically the first time both are up, e.g. on your first **Switch to Wi-Fi**), or tick
   **Protect this network**.

## Using it
- **Before unplugging:** menu › **Switch to Wi-Fi (Safe Unplug)** or the global shortcut (default ⌃⌥⇧⌘L, recordable in
  Settings › Switching). A progress window shows each step; when **Safe to unplug LAN** appears, unplug. (It first checks the internet works over Wi-Fi with the
  stable address; if not, traffic stays on the LAN and you see **Stayed on LAN**.)
- **Changed your mind:** press the shortcut again (or menu › **Back to LAN**) while still plugged in —
  traffic moves back to the LAN, then Wi-Fi turns off.
- **Unplugged without warning:** LanGuard moves the address to Wi-Fi within about a second.
- **Plugging back in:** no shortcut needed. Once the LAN has an address, LanGuard moves the stable address
  to it; once the LAN reaches the internet, Wi-Fi turns off.
- **Brief link drop** (a cable or dock blip, or Ethernet dropping during sleep): once the link is back,
  LanGuard re-applies the address and its routes (a pause of about 2 s). Before 1.2.1 a blip could leave
  apps that use Apple's networking stack timing out on hosts they were using at that moment, while
  Terminal tools still worked; on older versions switch Connection Protection off and on to clear it.

## Example: agents keep running through a meeting
This is what Connection Protection is for: AI coding agents (Claude Code, Codex) and other long-lived SSH or
WebSocket sessions stay connected while the Mac moves between LAN and Wi-Fi.
1. You work in the office, the Mac on a dock wired to the LAN, agents running in a few terminals.
2. Time for a meeting: press the **Switch to Wi-Fi** shortcut. LanGuard turns Wi-Fi on, checks the
   internet answers through it, moves traffic to Wi-Fi and shows **Safe to unplug LAN**.
3. Unplug and walk to the meeting. The agents keep running: their connections still use the same address,
   now on Wi-Fi.
4. Back at your desk, plug the dock in. LanGuard moves traffic back to the LAN before it turns Wi-Fi off, so
   the sessions don't drop.

This needs the office LAN and Wi-Fi on the same router, and the same Wi-Fi network in the meeting room
(see [Limits](#limits)).

## Safety
- Everything it changes is one extra address + two routes (`0.0.0.0/1`, `128.0.0.0/1`), plus copies of
  those routes limited to the other connection (so apps bound to it, e.g. Tailscale DNS, keep working); nothing is
  persistent — a reboot clears it.
- A root **guardian** checks every ~3 s and removes everything if the address isn't on a live link, the
  router changed, a VPN/exit node took over routing, or the router or the internet stops answering through it. It
  works even if LanGuard crashes or hangs.
- After an unhealthy teardown the network is paused for 30 minutes.
- Quitting LanGuard keeps protection (a quit/update doesn't cut connections); the guardian guards it and
  the next launch takes over. While LanGuard is quit, an unplug makes the guardian remove it within seconds.

## Panic — restore normal networking
1. Menu › **Restore Normal Networking (Panic)** (top item). If it fails, an alert shows the Terminal command, with a **Copy Command** button. Re-enable later from the menu (**Re-Enable Connection Protection**).
2. Terminal, works even if LanGuard is hung (asks for your password): `sudo /Library/PrivilegedHelperTools/languard-net panic`. The repo also ships [`Scripts/languard-panic.sh`](https://github.com/roypadina/LanGuard/blob/main/Scripts/languard-panic.sh), which does this and falls back to the one-liner below; you can bind it in Raycast as an optional Script Command.
3. Even without LanGuard or its helper: run `sudo -s`, then paste:
   ```sh
   for n in 0.0.0.0/1 128.0.0.0/1; do i=$(route -n get -net $n 2>/dev/null | awk '$1=="interface:"{print $2}'); case $i in en[0-9]*) route -q -n delete -net $n;; esac; done; for i in $(ifconfig -l | tr ' ' '\n' | grep -E '^en[0-9]+$'); do p=$(ipconfig getifaddr $i); ifconfig $i | awk '/inet .* netmask 0xffffffff/{print $2}' | while read a; do [ "$a" != "$p" ] && ifconfig $i inet $a -alias; done; done; rm -f /var/run/languard-net.state; touch /var/run/languard-net.panic
   ```
4. Reboot.

## Limits
- IPv4 only; DHCP on both LAN and Wi-Fi; LAN and Wi-Fi on the same router.
- Not for full-tunnel VPNs ("send all traffic"). Split-tunnel VPNs and Tailscale work.
- Pulling a whole dock removes its adapter: VPN clients bound to it (e.g. OpenVPN-based) may need a
  manual reconnect; some routers with hardware NAT acceleration may stall connections that were
  mid-transfer during an *unannounced* pull — use **Switch to Wi-Fi** first.
- Some USB/dock adapters don't report a cable pulled from the dock itself; pull the dock or use the
  shortcut.
- Uninstall: Settings › Protection › **Uninstall helper…**.
