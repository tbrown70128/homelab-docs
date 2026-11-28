# Incident: A stuck background job overheated the server, and nothing noticed

**Date:** November 2026
**Severity:** Medium. Every service on the lab server was down for about 7 hours overnight. No data was lost.

## Summary

A Nextcloud background job got stuck in a loop and held one CPU core at 100% for 13 hours. The laptop's cooling couldn't keep up, the CPU sat at 95–98°C, and the hardware's 100°C thermal cutoff powered it off instantly. Nothing alerted on the temperature, nothing reported the server as down (every alert source ran on the server itself), and nothing could power it back on, because the existing recovery only handled power cuts. It stayed off until someone pressed the power button the next morning.

## Timeline

1. **09:25 UTC:** Nextcloud's daily Announcements crawler job started and never finished. One PHP process inside the Nextcloud container went to about 99% of one core.
2. **About 09:30:** the CPU went from about 60°C to 95°C and stayed there, with the fan at full speed. Load average was only about 2.5.
3. **23:02:** the CPU's thermal cutoff powered the laptop off mid-operation. The journal ends mid-stream with no shutdown sequence.
4. **06:12 the next day:** the server was found off and switched on by hand. The journal and two filesystems were flagged as not cleanly shut down.
5. **Investigation:** the charger was connected and the Pi (on the same power) had stayed up, which ruled out a power cut. Netdata's sensor history showed the 13 hours at 95–98°C, its per-container CPU charts pointed to the Nextcloud container, and Nextcloud's job table showed the crawler job still marked as running since 09:25.
6. **Confirmed:** running that one job by hand sent it straight to 95% CPU until a 60-second time limit killed it.
7. **Fixed:** the Announcements app was disabled. Monitoring and automatic recovery were then added, and each piece was tested (see below).

## Root cause

**Direct cause:** the Nextcloud Announcements crawler (app 7.0.0 on Nextcloud 35.0.3) loops forever.

**Why it took the server down:** the laptop sits closed in a vertical stand. Its cooling has so little headroom that one busy core reaches the thermal cutoff.

**Why it stayed down for 7 hours:**
- **No temperature alert:** Netdata had the history, but nothing watched it.
- **No down alert:** every alert source (Uptime Kuma, and the new scripts) runs on the server, so a dead server can't say it's dead.
- **No recovery:** the existing power-guard only sets a wake-up alarm before its own low-battery shutdown. A hardware thermal cutoff gives the operating system no chance to set one, and the laptop has no "power on when AC is connected" firmware option.

## What worked

- **Ruling out a power cut quickly:** the charger readings and the Pi's uptime did it.
- **Netdata's history:** temperatures, fan speed and per-container CPU narrowed the cause to one container in one minute without any extra tooling.
- **Reproducing before fixing:** running the suspect job once, with a time limit, proved the cause before anything was changed.
- **Testing recovery for real:** the first real test of the auto power-on failed, and the second, after a fix, passed.

## Corrective actions

| Action | Status |
| --- | --- |
| Disable the Nextcloud Announcements app | Done |
| Alert in Discord when the CPU is at 90°C for 5 minutes or reaches 97°C, naming the top CPU users | Done; tested with simulated readings |
| Shut down cleanly at 98°C with a 20-minute wake alarm, instead of hitting the hard cutoff | Done; dry-run tested |
| Rolling wake alarm, so the server powers itself back on about 10 minutes after any sudden power-off. Deliberate shutdowns stay off, and it stops after 3 in 6 hours | Done; real power-button test failed, then passed after a fix |
| Hardware watchdog, so a hard freeze resets the machine after 60 seconds | Didn't work: a later freeze and a deliberate crash both went un-reset. Replaced by reboot-on-panic, see [the freeze write-up](2026-11-server-freeze-and-recovery-gaps.md#follow-up-a-second-freeze) |
| Raspberry Pi watches the server and posts down / back-up messages to Discord | Done; dry-run tested |
| Pi records internet outages and sends them, with any alerts it couldn't send, once the connection is back | Done; tested against a local test webhook |
| Outside monitoring (healthchecks.io) that alerts while the internet or house power is down | Done; both checks reporting |
| Improve cooling: clean the fan and vents, reconsider the closed lid | Planned, see [roadmap](../roadmap.md) |

## Lessons

- **Check temperatures first:** when a laptop server stops with no shutdown and no error, look at temperatures before blaming software.
- **Alerts need an outside view:** monitoring that runs on the machine it watches can't report that machine's outage. Something else has to notice the silence, and something outside the house has to notice when the internet is down.
- **Test the exact failure:** a real-time clock alarm that wakes a machine from a clean shutdown doesn't prove it will after a hard power-off. Linux only enables the firmware's RTC wake event during a clean shutdown, so a rolling alarm has to enable it itself.
- **Don't trust the distro's defaults:** Ubuntu blacklists the hardware watchdog driver, and `systemd-modules-load` honours that list, so the watchdog needs an explicit `modprobe` at boot.
- **Limit automatic restarts:** a persistent fault shouldn't be able to cycle the machine all night.
