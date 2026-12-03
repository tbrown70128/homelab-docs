# Incident: Router DHCP stopped, server lost its address and rebooted twice

**Date:** December 2026
**Severity:** Medium. Every service on the lab server was unreachable for about 35 minutes, and two containers stayed down until started by hand.

## Summary

The mesh router stopped answering DHCP. When the lab server's 2-hour lease expired, it lost its IPv4 address and default route while the physical link stayed up. The network watchdog treated this as a hung adapter and rebooted the server twice before the router recovered. The server now uses a static address.

## Timeline

1. Shortly after 8 AM Eastern, the server lost its address (`br0: DHCP lease lost`). DNS, the outside health ping and Tailscale failed right away.
2. After 3 minutes the network watchdog reset the USB ethernet adapter, which didn't help. After 10 minutes it did a clean reboot.
3. After that boot the server never got an address. The watchdog rebooted it again 15 minutes later, its second of three allowed reboots that day.
4. On the third boot the router answered DHCP after about 2 minutes, and the server came back.
5. The logs showed clean shutdowns, no crash or heat event, and LAN traffic still reaching the server during the outage. That ruled out the server and pointed to the router's DHCP.
6. Two containers that publish ports on the server's LAN address had failed to start during the address-less boots (`cannot assign requested address`). They were started by hand.
7. The server's bridge was switched to a static address, applied with an automatic rollback timer in case it cut the server off.

## Root cause

The router's DHCP server stopped answering renewals, so the lease ran out. The cause on the router side isn't known.

**Why the impact was larger than it needed to be:**
- A server with fixed services depended on DHCP for its address. It had a reservation on the router, but a reservation only helps while the router's DHCP is answering.
- The watchdog's only remedies were an adapter reset and a reboot, and neither fixes a router-side problem.
- Docker doesn't retry when a port binding fails, so containers bound to one specific address stay down if that address is missing at boot.

## What worked

- Reading the watchdog's own log, which said "no default route" rather than "router unreachable". That pointed at addressing, not the link.
- Checking that LAN traffic was still arriving during the outage. That ruled out the cable, adapter and switch.
- Applying the network change with a timed rollback, so a mistake couldn't lock the server out.
- Counting running containers against the usual total after recovery, which caught the two that stayed down.

## Corrective actions

| Action | Status |
| --- | --- |
| Static address on the server's bridge | Done |
| Keep the router's existing reservation for that address, so it isn't handed to another device | Done (already in place) |
| Network watchdog: when the link is up and receiving traffic but there's no address, renew the lease instead of resetting or rebooting | Done |
| Check the router for a firmware update or restart around the time of the outage | Planned |

## Lessons

- Servers shouldn't depend on DHCP for their own address. A reservation or a static address takes one failure out of the picture.
- A watchdog should match its remedy to the failure. Rebooting the client can't fix a router-side problem, and it uses up the reboot budget meant for real hangs.
- After any unplanned reboot, check that every service came back, not just the host.
