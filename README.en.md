# Homelab Portfolio

[Deutsche Version](README.md)

My homelab for learning and experimenting: a single virtualization host running a
firewall, DNS filter, Wi-Fi controller and a Windows domain. This repo describes the
setup and the reasoning behind it. All example configs contain placeholders only, no
real values.

## Overview

| Component | Role | Implementation |
|---|---|---|
| Proxmox VE | Hypervisor for all services | Bare metal on a mini PC |
| OPNsense | Firewall and router for the internal segment | VM |
| AdGuard Home | DNS filter for the home network | LXC container |
| UniFi Network Application | Management of the UniFi access points | Docker inside an LXC container |
| Windows Server | Domain controller (Active Directory, DNS) | VM with UEFI and TPM |
| secwatch | Checks BSI advisories against my systems, updates on approval | LXC container, Cloudflare Tunnel |
| GLPI | Ticket system and inventory for practice | LXC container |
| Checkmk | Monitoring of servers and services | LXC container |
| Windows PC | Hardened client with backups and update approval | Separate VLAN behind OPNsense |

## Architecture

```mermaid
flowchart TB
    internet((Internet)) --- router[Home router]
    router --- lan

    subgraph host[Proxmox host]
        lan[vmbr0<br/>LAN / management]
        internal[vmbr1<br/>internal segment, VLAN-aware]

        dns[AdGuard Home<br/>LXC]
        dc[Windows Server<br/>domain controller<br/>VM]
        opnsense[OPNsense<br/>VM]
        wlc[UniFi controller<br/>LXC + Docker]

        lan --- dns
        lan --- dc
        lan ---|WAN| opnsense
        opnsense ---|LAN, VLAN trunk| internal
        lan --- wlc
        internal --- wlc
    end

    internal --- usbnic[USB network adapter]
    usbnic --- switch[Switch]
    switch --- ap[UniFi access points]
    switch --- clients[Workstations / test devices]
```

The host has two bridges:

- `vmbr0` is connected to the home network. It carries management, AdGuard, the
  domain controller and the WAN side of OPNsense.
- `vmbr1` is VLAN-aware and sits on an additional USB network adapter. It hosts an
  internal segment that lies entirely behind OPNsense.

## Why each component?

### Proxmox VE

Free, based on Debian, and runs both VMs (KVM) and containers (LXC).
Snapshots and backups make it easy to break things and restore them, which is exactly
what a homelab is for.

### OPNsense

A real firewall distribution instead of just rules on the
home router. I wanted to learn routing, VLANs, firewall rules and DHCP the way they
appear in corporate networks. As a VM, the firewall can be snapshotted before I change
any rules.

### AdGuard Home

Blocks ads and tracking via DNS for every device on the network,
without installing anything on the devices. A small LXC container is more than enough.

### UniFi

The access points need a controller. Instead of dedicated hardware, the
UniFi Network Application runs as a Docker container together with a separate MongoDB
inside an LXC. The container is attached to both bridges so it can reach the devices
in the internal segment.

### Windows Server

I work with Active Directory every day in IT
support. My own DC lets me try out users, groups, GPOs and domain joins safely. The VM
uses UEFI, Secure Boot and a virtual TPM like a real, current server.

## What I learned

Networking taught me the most. Before this I only knew bridges, VLAN trunks and separate
segments in theory. Now I can follow a packet all the way to the internet.

A few things I ran into while building it:

- Docker only runs in unprivileged LXC containers with `nesting` and `keyctl`.
- Windows on KVM needs the VirtIO drivers during setup, otherwise it finds no disk.
- I use VMs for the firewall and Windows. LXC is enough for the DNS filter and controller.
- The UniFi controller's database sits in its own Docker network and cannot be reached from
  outside.

The real configs are versioned in a private repo, this one only has sanitized examples.

## secwatch: handling security advisories automatically

Every day the advisories of the German BSI are matched against the software running
on all systems. If something is affected, a validated update plan arrives by mail and
I approve it from my phone: no open port, snapshot first, automatic rollback.

More: [Flow and security design](secwatch/README.en.md)

## Windows PC: hardening and integration

Separate accounts, BitLocker, backups the PC cannot delete, SSH with 2FA and updates only
after approval. Also game streaming across network boundaries and a local language model.

More: [Setup and measures](windows-pc/README.en.md)

## Example configs

All values are placeholders (`192.168.X.X`, `example.local`, `<PASSWORD>` etc.).

| File | Contents |
|---|---|
| [`examples/network-interfaces.example`](examples/network-interfaces.example) | Proxmox host networking with two bridges |
| [`examples/lxc-docker.conf.example`](examples/lxc-docker.conf.example) | Unprivileged LXC container with Docker support |
| [`examples/vm-windows-dc.conf.example`](examples/vm-windows-dc.conf.example) | Windows VM with UEFI, TPM and VirtIO |
| [`examples/vm-opnsense.conf.example`](examples/vm-opnsense.conf.example) | Firewall VM with WAN and VLAN trunk |
| [`examples/unifi-compose.example.yml`](examples/unifi-compose.example.yml) | UniFi Network Application with MongoDB |
