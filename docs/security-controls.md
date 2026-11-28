# Security controls

Controls currently in place on the lab, with an honest status for each. The last column gives the closest NIST Cybersecurity Framework 2.0 category as a light mapping. A fuller assessment is planned as a separate project.

Status key: **Implemented**, **Partial**, **Gap**.

| # | Control | How it is implemented | Status | CSF 2.0 |
| --- | --- | --- | --- | --- |
| 1 | No inbound exposure | All router port forwards closed. Remote access only through the tailnet or a managed cloud relay | Implemented | PR.IR |
| 2 | Strong remote authentication | Tailscale device identity for the tailnet. Two-factor authentication on Home Assistant. SSH to the server accepts keys only, with password login disabled | Implemented | PR.AA |
| 3 | Credential management | Self-hosted password manager. Service secrets live in `.env` files with `chmod 600` and are excluded from version control. File permissions were checked in an October 2026 audit. Credentials and certificates left behind by retired services were removed | Implemented | PR.AA, PR.DS |
| 4 | Least privilege for integrations | The Homepage dashboard uses view-only accounts and per-service app passwords, and runs without access to the Docker socket. Netdata no longer mounts the socket. Uptime Kuma reads container status through a filtering proxy that allows read-only container queries, instead of holding the socket itself | Implemented | PR.AA |
| 5 | Controlled change | Hosts take security updates through `unattended-upgrades`. Every service is defined in a compose file. All service images are pinned to an explicit version, and the supporting database and cache images to a major version. Updates are deliberate: change the pin, recreate one service, then verify. Restart policy is `unless-stopped` or `always`. One change at a time during troubleshooting | Implemented | PR.PS |
| 6 | DNS filtering | Pi-hole blocklists with per-client groups, resolving through a local Unbound instance | Implemented | PR.IR |
| 7 | Availability monitoring and recovery | Uptime Kuma checks services and a status page. Netdata tracks host metrics. Both hosts power themselves back on after a power cut, and a watchdog resets the network adapter or reboots when the router is unreachable. The Pi is a backup Tailscale subnet router. The server alerts on CPU temperature, shuts down cleanly before the thermal cutoff, powers itself back on after a sudden power-off, and reboots itself after a kernel crash or lockup. The Pi alerts when the server is down and reports internet outages afterwards, and healthchecks.io alerts from outside during internet or power outages. See [automatic recovery](architecture.md#automatic-recovery) | Implemented | DE.CM, RC.RP |
| 8 | Asset inventory | Service inventory and reserved ports are documented in [architecture](architecture.md) | Partial | ID.AM |
| 9 | Data separation | Bulk data lives on a separate drive from the system disk | Implemented | PR.DS |
| 10 | Backups | Backrest runs a nightly, encrypted restic backup of service data (photos, files, documents, the password manager, and app configs) to an external drive, keeping 7 daily, 4 weekly, and 6 monthly snapshots. The Raspberry Pi pulls a mirror of that repository every night, so a second copy lives on separate hardware, and keeps changed or deleted files for 30 days in case the source is damaged. Paperless is captured through its own exporter and Home Assistant writes nightly backups to the server over a single-client NFS share, so both are included. Live database folders are excluded in favor of dumps or exports. The password manager also has its own age-encrypted nightly archive. The repository password, the password manager recovery code, and the Home Assistant backup key are kept offline. A full restore drill is still planned, and every copy is still inside the house | Partial | PR.DS |
| 11 | Network segmentation | Smart home devices share the LAN with servers | Gap | PR.IR |
| 12 | Redundant DNS | A second Pi-hole with its own Unbound runs on the Raspberry Pi and is the router's secondary DNS. Its configuration is synced from the primary every hour with `nebula-sync` (Teleporter) | Implemented | PR.IR |
| 13 | Incident review | Blameless write-ups kept in [incidents](incidents/) | Implemented | ID.IM |

Gaps and partial items are tracked in the [roadmap](roadmap.md).

## Reading this table

CSF 2.0 identifiers are category level, such as PR.AA (identity management, authentication, and access control) and PR.DS (data security). They show where a control fits. They are not a claim of formal compliance with any framework.
