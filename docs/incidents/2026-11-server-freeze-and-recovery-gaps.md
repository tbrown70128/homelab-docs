# Incident: Server froze overnight and exposed gaps in recovery

**Date:** November 2026
**Severity:** Medium. Every service on the lab server was down for about 13 minutes, and remote access to the rest of the home network went with it.

## Summary

The lab server froze hard just before 4 AM Eastern and needed a manual power-on. While it was down, the Raspberry Pi also looked unreachable, even though it was running normally. The investigation found no definite cause for the freeze, but it showed that the lab couldn't recover from three common failures without someone at the keyboard: a power cut longer than the battery lasts, a hung network adapter, and the server being down while I'm away.

## Timeline

1. The server stopped responding. The system journal ended mid-entry during routine DNS traffic, with no shutdown sequence and no error. The next boot reported the journal as uncleanly shut down.
2. Checks ruled out the usual causes. No out-of-memory kills, kernel panic, lockup warning, overheating, or disk error. The laptop battery was nearly full and on AC, so it wasn't a power cut.
3. Activity data from `sar` showed swap at 99.9% and I/O wait at 21% shortly after the nightly backup started, about half an hour before the freeze. That became the leading theory.
4. The Pi seemed down too. Its own logs showed it working the whole time. The server was the tailnet's only subnet router, and Windows Tailscale sends LAN traffic through the subnet router even from inside the house, so with the server off, the Pi's LAN address couldn't be reached. Stale SSH host keys from an earlier reflash, and the Pi-hole admin page being on a non-default port, made it look worse.
5. The Pi was made a second subnet router so the tailnet fails over between the two.
6. Wake-on-LAN was tried as a way to power the server back on after a power cut. A real test failed: the firmware only allows USB devices to wake the laptop from sleep, and its ethernet adapter is on a USB hub.
7. A real-time clock alarm test succeeded, and an automatic power-on cycle was built on it.
8. The Pi's Argon case was set to power on whenever it gets power, and a network watchdog was added on both machines.

## Root cause

**The freeze:** not confirmed. The evidence points to memory pressure during the nightly backup, which had already filled swap once the night before. A hardware fault (memory, firmware) hasn't been ruled out.

**Why the impact was larger than one server:**
- Tailscale access to the whole LAN depended on that one server.
- Neither the server nor the Pi could power themselves back on after losing power.
- Nothing would have recovered a hung network adapter.

## What worked

- Reading what the logs *didn't* say. A journal that just stops, with no shutdown, means a freeze or power loss, not a software problem.
- Lining up the failure time against scheduled jobs. The backup fit the timing better than the change I first suspected.
- Checking the Pi from its own logs instead of trusting how it looked from my desktop.
- Testing each recovery idea for real before relying on it. The Wake-on-LAN plan looked right on paper and failed its first real test.
- Checking a suspicious DNS answer before treating it as hijacking. The "odd" addresses belonged to Google.

## Corrective actions

| Action | Status |
| --- | --- |
| Make the Pi a second Tailscale subnet router so LAN access survives the server being down | Done |
| Power the server off cleanly at 20% battery with a 30-minute clock alarm, and keep it off until AC power returns | Done; alarm wake tested for real, the full cycle tested in a dry run only |
| Set the Argon case to power on as soon as the Pi gets power | Done, tested |
| Add a network watchdog: reset the adapter, then reboot, only when the router is unreachable, at most 3 reboots a day | Done on both; adapter reset tested for real, reboot in a dry run only |
| Move heavy Nextcloud background jobs to a maintenance window clear of the backup | Done |
| Measure memory use during the nightly backup; run a memory test if the server freezes again | Planned, see [roadmap](../roadmap.md) |
| Run a real power-cut test with the charger unplugged | Planned |

## Lessons

- A single subnet router is a single point of failure for remote access to everything behind it.
- "Restart when the internet is down" causes reboot loops during an ISP outage. Only reboot when the fault is on the machine itself, and cap how often it can happen.
- Wake-on-LAN depends on firmware, not just the network adapter. Check `/proc/acpi/wakeup` for which sleep states each device can wake the machine from.
- An automatic recovery isn't real until it's been tested for real.

## Follow-up: a second freeze

Two days later the server froze the same way: the journal just stops, temperatures normal, charger connected. It had to be switched off by hand.

- **Suspect found:** the server is wired-only, but its Wi-Fi card was logging PCIe correctable errors about 26 times a minute, with link power saving (ASPM) on. This card model is known for freezing Linux. It's now blacklisted and taken off the PCIe bus at every boot, and the errors stopped at once. Not proven, because the errors were constant.
- **The hardware watchdog doesn't work on this laptop.** It was running and didn't reset this freeze, or a deliberate kernel crash afterwards.
- **Replacement:** the kernel now panics on soft lockups, hard lockups and oopses, and reboots 10 seconds after a panic. A deliberate crash came back in 36 seconds with no one touching it.
- **Alerting gap:** the Raspberry Pi's DNS goes through the server, so it couldn't send its "server down" alert until the server was back. It now falls back to public DNS. The outside check (healthchecks.io) alerted correctly.

**Lessons:** a watchdog that reports "running" can still do nothing, so test it with a real hang. Monitoring that needs DNS from the machine it watches goes quiet exactly when it's needed.
