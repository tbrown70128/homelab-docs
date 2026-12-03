# Roadmap and open gaps

Work I know needs doing, roughly in priority order. Each item links to the control it affects in [security controls](security-controls.md).

| Priority | Item | Why it matters | Control |
| --- | --- | --- | --- |
| 1 | Write a restore runbook and run a full restore drill | Decrypting a backup has been tested. A backup is only fully proven when a restore into a working service succeeds. The Raspberry Pi's copy should be part of the drill | 10 |
| 2 | Keep a backup copy outside the house | The server, the external drive, and the Pi's copy all sit in the same home. Fire or theft could still take every copy | 10 |
| 3 | Add a DNS health monitor in Uptime Kuma | Detect resolver problems on either Pi-hole before devices start failing | 7, 12 |
| 4 | Separate smart home devices from servers | Limit what a compromised device can reach. An earlier attempt was unstable, so plan it and test one device group at a time | 11 |
| 5 | Review Tailscale access rules | Restrict which devices can reach which services, now that the Pi is on the tailnet as well | 1, 2 |
| 6 | Add sanitized compose files for the remaining services | Make the whole lab reproducible from this repo | 5, 8 |
| 7 | Find the cause of the November server freeze | Watch memory use during the 08:00 UTC backup, and run a memory test if it freezes again. Temperatures were normal before it, so it wasn't heat. It froze the same way on Nov 28. The unused Wi-Fi card, which logged PCIe errors constantly, is now switched off as the top suspect, and the kernel reboots itself after a lockup. Watch whether it happens again See the [incident write-up](incidents/2026-11-server-freeze-and-recovery-gaps.md) | 7 |
| 8 | Run a real power-cut test | The clock-alarm wake was tested for real, but the low-battery power-off cycle has only had a dry run. It needs a test with the charger unplugged | 7 |
| 9 | Decide on a backup exit node | The server is the only exit node, so devices using it lose internet when it's down | 7 |
| 10 | Improve the server's cooling | One busy core was enough to reach the 100°C thermal cutoff. Clean the fan and vents, and reconsider running it closed in a vertical stand. See the [thermal shutdown write-up](incidents/2026-11-server-thermal-shutdown.md) | 7 |
| 11 | Physically remove the unused Wi-Fi card | It's switched off in software as the suspected cause of hard freezes. Removing it is the permanent fix | 7 |
| 12 | Reserve the server's address in the router, and install the updated network watchdog on the Pi | The server now has a static address, but the router could still give that address to another device. The updated watchdog renews the DHCP lease instead of rebooting when the router's DHCP fails; it's on the server, but the Pi still runs the old version. See the [DHCP incident](incidents/2026-12-router-dhcp-lease-loss.md) | 7 |

## Done recently

- **December 2026:** After the router's DHCP stopped answering and the server lost its address (two needless watchdog reboots), gave the server a static address. See the [incident write-up](incidents/2026-12-router-dhcp-lease-loss.md)
- **November 2026:** Turned Unbound's logging down from debug with every query logged (about 700 lines a minute, which had grown the journal to 3.9 GB) to errors and warnings. Pi-hole already logs queries
- **November 2026:** After a stuck Nextcloud job overheated the server into a thermal shutdown, added CPU temperature alerts, a clean shutdown before the cutoff, automatic power-on after any sudden power-off, a hardware watchdog, down alerts from the Pi, after-the-fact internet outage reports, and healthchecks.io outside monitoring. Fixed an Uptime Kuma Pi-hole monitor that was checking the wrong host. See the [incident write-up](incidents/2026-11-server-thermal-shutdown.md)
- **November 2026:** After an overnight server freeze, made the lab recover by itself: the Pi is a backup Tailscale subnet router, both hosts power back on after a power cut, and both run a network watchdog. See the [incident write-up](incidents/2026-11-server-freeze-and-recovery-gaps.md)
- **November 2026:** Brought the Raspberry Pi 4 back as the second Pi-hole and made it the router's secondary DNS. `nebula-sync` on the server pushes a full Teleporter sync from the primary every hour. Closes the old "unfiltered fallback" gap
- **November 2026:** Added a second copy of all backups on separate hardware. The Pi pulls an encrypted mirror of the server's restic repository every night, with 30 days of protection against deletions upstream
- **November 2026:** Added Paperless (nightly export) and Home Assistant (nightly backup over NFS) to the server's restic backups
- **November 2026:** Wrote down the restic repository password, the password manager recovery code, and the Home Assistant backup key, and keep them off the server
- **November 2026:** Patched the Pi (53 updates, new kernel and bootloader) and turned on automatic security updates
- Closed all router port forwards and retired the self-managed WireGuard server
- Moved Actual Budget off a public hostname and onto Tailscale Serve
- Removed a container platform that obscured volume paths and moved its apps to plain compose files
- Replaced an ad hoc reverse proxy container with a compose-managed, version-pinned one
- Switched SSH to key-only login and removed an unused key
- Turned off an unused file sharing service and moved large file transfers to SFTP
- Pinned every container image to an explicit version
- Removed Docker socket access from Netdata and put Uptime Kuma's behind a read-only filtering proxy
- Encrypted the password manager backups with the key kept offline, and tested decryption
- Removed leftover credentials, certificates, scheduled jobs, and firewall rules from retired VPN and dynamic DNS setups
