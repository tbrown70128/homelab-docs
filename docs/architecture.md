# Architecture

## Hardware

| Device | Role | Notes |
| --- | --- | --- |
| Repurposed laptop | Lab server | Ubuntu, Docker Compose, runs the Home Assistant VM. Its battery carries it through short power cuts; see [automatic recovery](#automatic-recovery) |
| External media drive | Bulk storage | Separate from the system disk, holds media, photos, and file sync data |
| Raspberry Pi 4 | Secondary DNS and backup copy | Raspberry Pi OS on a USB SSD in an Argon ONE M.2 case. Runs the second Pi-hole and Unbound, is the backup Tailscale subnet router, and holds a nightly mirror of the server's encrypted backups. The case is set to power on whenever it gets power |
| Mesh router | Gateway and DHCP | Hands out the Pi-hole as primary DNS |
| Managed switch | Wired connectivity | Available for future segmentation |

## Virtualization

Home Assistant OS runs as a single virtual machine on the lab server. The VM is managed with libvirt (`virsh`) and runs on QEMU with a bridged network interface, so it gets its own address on the LAN. Everything else runs in Docker or directly on the host.

Useful commands for checking the VM:

```
virsh list --all
virsh dominfo <vm-name>
```

## Where each service runs

Pi-hole, Unbound, and Tailscale run directly on the host. Home Assistant runs in the VM. All other services run in Docker, each defined in its own compose file.

Large files are copied to the media drive over SFTP, which uses the same key-only SSH access as server administration. The only file share on the host is a single NFS export for Home Assistant's backups, limited to the Home Assistant VM's address by both the export rules and the host firewall. See [decision 0005](decisions/0005-nfs-share-for-home-assistant-backups.md).

## Service inventory

| Service | Purpose | Runs in | Access |
| --- | --- | --- | --- |
| Home Assistant | Smart home automation | VM | `.home` name on the LAN, cloud relay for remote |
| Pi-hole and Unbound | DNS filtering and recursive resolver | Host | LAN DNS for all clients |
| Nginx Proxy Manager | Reverse proxy for internal names | Docker | LAN |
| Tailscale | Remote access, subnet router, exit node | Host | Tailnet |
| Jellyfin | Media streaming | Docker | `.home` name, tailnet for remote |
| Immich | Photo library | Docker | `.home` name, tailnet for remote |
| Nextcloud | File sync and storage | Docker | Tailscale Serve (HTTPS) |
| Vaultwarden | Password manager | Docker | Tailscale Serve (HTTPS) |
| Actual Budget | Budgeting | Docker | Tailscale Serve (HTTPS) |
| Paperless-ngx | Document archive | Docker | `.home` name |
| Mealie | Recipes and meal planning | Docker | `.home` name |
| Uptime Kuma | Availability monitoring | Docker | `.home` name |
| Netdata | Host metrics | Docker | `.home` name |
| MySpeed | Internet speed tests | Docker | `.home` name |
| Homepage | Dashboard for the whole lab | Docker | `.home` name |
| Backrest | Scheduled restic backups and their web interface | Docker | `.home` name |

## Reserved ports on the lab server

Port conflicts have caused an outage before (see the [incident write-up](incidents/2026-10-npm-port-collision.md)), so every port in use is tracked here. Check this table before adding a service or a Tailscale Serve address.

| Port | Owner | Notes |
| --- | --- | --- |
| 22 | SSH | Host administration |
| 53 | Pi-hole | DNS for the LAN |
| 5335 | Unbound | Localhost only, upstream for Pi-hole |
| 80, 443 | Nginx Proxy Manager | Reverse proxy |
| 81 | Nginx Proxy Manager | Admin interface |
| 1901, 7359, 8097, 8921 | Jellyfin | DLNA, client discovery, web, HTTPS |
| 2283 | Immich | Web interface and API |
| 3000 | Homepage | Dashboard |
| 3001 | Uptime Kuma | Monitoring |
| 5216 | MySpeed | Speed tests |
| 8080 | Nextcloud | Web interface |
| 8222 | Vaultwarden | Localhost only, published through Tailscale Serve on 9443 |
| 2049 | NFS | Home Assistant backup share. Firewall allows the Home Assistant VM only |
| 8800 | Pi-hole | Web interface |
| 9898 | Backrest | Web interface |
| 9925 | Mealie | Web interface |
| 15006 | Actual Budget | Web interface |
| 19999 | Netdata | Web interface |
| 8443 | Tailscale Serve | Actual Budget |
| 9443 | Tailscale Serve | Vaultwarden |
| 10000 | Tailscale Serve | Nextcloud |

## Automatic recovery

The lab should come back by itself after the common failures, without anyone at the keyboard. See the incident write-ups on the [freeze](incidents/2026-11-server-freeze-and-recovery-gaps.md) and the [thermal shutdown](incidents/2026-11-server-thermal-shutdown.md) for why each piece exists.

| Failure | Lab server | Raspberry Pi |
| --- | --- | --- |
| Power cut | Runs on battery. At 20% it sets a 30-minute real-time clock alarm and powers off. Each time the alarm wakes it, it checks for AC power before starting any services, and powers off again if there's none. Back within about 30 minutes of power returning | Boots as soon as power returns (Argon case jumper set to "Always On") |
| Router DHCP stops answering | The server uses a static address, so it keeps its address and route. Its DNS falls back from the local Pi-hole to the Pi, then a public resolver. See the [incident](incidents/2026-12-router-dhcp-lease-loss.md). On a DHCP host, the watchdog sees that the adapter is still receiving traffic and asks for a new lease every minute instead of resetting or rebooting | Still uses DHCP. The new watchdog behaviour is waiting to be installed |
| Hung network adapter | A watchdog resets the adapter after 3 minutes without reaching the router, and reboots after 10, at most 3 times a day. It resets the physical adapter, not the bridge, so the Home Assistant VM isn't disconnected | Same watchdog |
| Internet down, router fine | Logged only. A reboot can't fix an ISP outage | Logs the outage and posts it to Discord, with any alerts it couldn't send, once the connection is back |
| CPU overheating | Discord alert at 90°C for 5 minutes or at 97°C, naming the top CPU users. At 98°C it shuts down cleanly and sets a 20-minute wake alarm | |
| Sudden power-off (thermal cutoff, crash, power button) | A rolling clock alarm, kept 10 minutes ahead, powers it back on. A clean shutdown clears it, so deliberate shutdowns stay off. Stops after 3 unexpected power-offs in 6 hours | |
| Hard freeze with power on | The kernel reboots itself 10 seconds after a crash or lockup (soft/hard lockup and oops all set to panic). Tested: back in 36 seconds. The Intel TCO hardware watchdog is loaded but did not reset two freezes, so it isn't relied on. After a freeze longer than 10 minutes, the pending clock alarm makes one long press of the power button enough: it powers straight back on | |
| Server down while I'm away | | Tailscale moves the LAN route to the Pi. The Pi posts down and back-up alerts to Discord, falling back to public DNS because its normal DNS goes through the server |
| Internet or house power down | Checks in with healthchecks.io every minute | Same. healthchecks.io alerts by email and Discord from outside the house when the check-ins stop |

Wake-on-LAN doesn't work on the server: the firmware only lets USB devices wake it from sleep, not from off, and its ethernet adapter is on a USB hub.

The clock alarm only wakes the server from a hard power-off if the firmware's RTC wake event is enabled. Linux only enables it during a clean shutdown, so the rolling-alarm script enables it itself.

## Diagram

```mermaid
flowchart TB
  subgraph Remote["Remote devices"]
    Phone["Phone and laptop with Tailscale"]
  end

  Cloud["Home Assistant cloud relay"]

  subgraph Home["Home LAN"]
    Router["Mesh router and DHCP"]
    Switch["Managed switch"]

    subgraph Server["Lab server: Ubuntu on repurposed laptop"]
      PiHole["Pi-hole and Unbound"]
      TS["Tailscale: subnet router and exit node"]
      NPM["Nginx Proxy Manager"]
      Apps["Docker apps"]
      HA["Home Assistant OS VM"]
    end

    Pi4["Raspberry Pi 4: secondary Pi-hole, backup subnet router, backup copy"]
  end

  Phone -->|"Tailscale tunnel"| TS
  Phone -.->|"failover when the server is down"| Pi4
  Phone -->|"Home Assistant app"| Cloud
  Cloud --> HA
  Router -->|"DHCP gives out DNS"| PiHole
  Router --- Switch
  Switch --- Server
  Switch --- Pi4
  TS -->|"routes LAN subnet"| NPM
  NPM --> Apps
  NPM --> HA
  Router -->|"secondary DNS"| Pi4
  Server -->|"nightly backup mirror"| Pi4
```
