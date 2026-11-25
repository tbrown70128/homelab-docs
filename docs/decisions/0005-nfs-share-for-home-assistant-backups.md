# 0005. A single-client NFS share for Home Assistant backups

**Status:** Accepted

## Context

Home Assistant runs as a VM on the lab server and kept its backups in two places only: inside the VM, and in Home Assistant Cloud, which keeps just the most recent backup. A failure of the server's disk or the VM would have lost every older backup.

The server's restic backups (Backrest) can only reach files on the host, not inside the VM. Home Assistant can write backups to network storage, but only over SMB or NFS. I had earlier turned off an unused file sharing service on the host to reduce attack surface (see the [roadmap](../roadmap.md)), so adding one back needed a deliberate decision.

Options considered:

1. **Leave it as it was.** No new service, but no real history of Home Assistant backups.
2. **Samba share with a dedicated user.** Password-based, but adds a full SMB stack and another credential to manage.
3. **NFS export limited to the Home Assistant VM's address.** Small, no new credentials, and controlled by export rules plus the host firewall.
4. **Have the host copy backups out of the VM over SSH or the Supervisor API.** No share needed, but more moving parts and a long-lived token.

## Decision

Export one folder, `/mnt/media/backups/homeassistant`, over NFS to the Home Assistant VM's reserved address only:

- Export options `rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000`, so every write is mapped to an unprivileged user and root on the client gets no special rights.
- UFW allows TCP 2049 from that one address. Everything else is still denied.
- The VM's address is reserved on the router, so the rule can't silently stop matching or start matching another device.
- The folder sits inside `/mnt/media/backups`, which Backrest already backs up. From there the Raspberry Pi's nightly mirror picks it up too.

## Consequences

**Better**
- Home Assistant backups now follow the same path as everything else: local, external drive, and the Raspberry Pi
- No new passwords or API tokens
- The exposure is one folder, one client, one port

**Costs**
- NFS trusts the client's address. Any device that took over the Home Assistant VM's address on the LAN could read and write the share. That's acceptable on a home LAN while smart home devices share the network, but network segmentation ([roadmap](../roadmap.md)) would reduce the risk further
- One more service on the host to keep patched
- If the Home Assistant VM's address ever changes, backups to the share stop until the export and firewall rule are updated
