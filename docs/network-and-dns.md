# Network and DNS

## Addressing

The lab server, the Raspberry Pi, and the Home Assistant VM each have a DHCP reservation on the mesh router, so their addresses never change. The Home Assistant reservation matters because the NFS backup share is limited to that one address. Examples in this repo use `192.168.x.10` for the server.

Everything shares one flat LAN, including servers, computers, and smart home devices. I tried a separate network for smart home devices before and it was never stable, so I went back to a single network. Trying again with a more careful plan is on the [roadmap](roadmap.md).

## DNS flow

```mermaid
flowchart LR
  Client["LAN client"] -->|"DNS query"| PH["Pi-hole"]
  PH -->|"on a blocklist"| Block["Blocked answer"]
  PH -->|"allowed"| UB["Unbound on localhost:5335"]
  UB --> Auth["Root and authoritative servers"]
```

1. The router hands out the Pi-hole as the primary DNS server through DHCP.
2. Pi-hole checks each query against its blocklists and client group rules.
3. Allowed queries go to Unbound on localhost, which resolves recursively instead of forwarding to a third-party resolver. See [decision 0002](decisions/0002-pihole-with-local-unbound.md).

## Secondary DNS and its trade-off

The router hands out the server's Pi-hole as primary and a second Pi-hole on the Raspberry Pi 4 as secondary. Each one resolves through its own local Unbound, so neither depends on the other or on a third-party resolver.

`nebula-sync` runs on the server and pushes a full Teleporter sync (blocklists, groups, clients, and local DNS records) from the primary to the Pi every hour, then rebuilds gravity there. Make changes on the primary only, because the next sync overwrites changes made on the Pi.

The trade-off: if both Pi-holes are down, devices have no DNS at all, instead of falling back to an unfiltered public resolver. I accepted that, because the two run on separate hardware.

## Local names

Internal services use `.home` names. Pi-hole local DNS records point each name at the lab server, and Nginx Proxy Manager routes by hostname to the right container. This gives every service a readable name without a public domain or public certificates.

## Client groups

Pi-hole groups let different devices use different blocklists. Home Assistant can enable or disable a group on a schedule through the Pi-hole API, which allows stricter filtering for chosen devices at chosen hours.

Tailscale clients show up in Pi-hole under their tailnet addresses, not their LAN addresses. A device that is not assigned to a group by its tailnet address lands in the default group. When Tailscale clients were first pointed at Pi-hole this caused sites to fail to load. See the [incident write-up](incidents/2026-09-tailscale-clients-pihole-groups.md).

## DNS and smart home devices

Cloud-connected smart plugs and switches are sensitive to DNS behavior. Stale cached answers with a zero TTL once sent many of them into reconnect loops. See the [incident write-up](incidents/2026-10-pihole-stale-cache-smart-devices.md). After that fix, the Pi-hole cache optimizer is set to 0.

## Verifying DNS directly

When DNS looks wrong, query the server itself instead of guessing:

```
dig @192.168.x.10 example.com A +noall +answer
```

A healthy answer shows a positive TTL. This test separated a cache problem from a device problem during the smart device outage.
