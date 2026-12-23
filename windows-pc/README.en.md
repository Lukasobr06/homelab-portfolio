# Securing a Windows PC and connecting it to the homelab

🇩🇪 [Deutsche Version](README.md)

My personal Windows PC is mostly used for gaming. I still wanted it to behave roughly
like a managed company machine: separate accounts, encryption, central backups,
controlled remote access and updates that need approval. I did not want to keep a
domain running just for this, so everything is based on local policies and my homelab.

Addresses, ports, versions, schedules and account names are left out on purpose. The
code examples contain placeholders only.

## What started it

In early December 2026, CVE-2026-125690 was published, a critical TeamViewer
vulnerability rated CVSS 10.0. While cleaning up my PC I found an affected version.
[secwatch](../secwatch/README.en.md) had not reported it because only the servers were
in its inventory. I uninstalled TeamViewer and then added the PC to the checks.

- [BSI/CERT-Bund: WID-SEC-2026-5042](https://wid.cert-bund.de/portal/wid/securityadvisory?name=WID-SEC-2026-5042) (German)
- [TeamViewer: TV-2026-1017](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)

## Overview

```mermaid
flowchart TB
    internet((Internet)) --- router[Home router]
    router --- lan[Home network]
    lan --- mac[Admin device]
    lan --- tv[Streaming box<br/>at the TV]
    lan --- fw{OPNsense<br/>Firewall}

    subgraph host[Home server running Proxmox]
        dns[AdGuard Home]
        wlc[UniFi Controller]
        dc[Windows Server<br/>Domain Controller]
        sw[secwatch]
        glpi[GLPI<br/>tickets, inventory]
        cmk[Checkmk<br/>monitoring]
        gate[SSH gateway<br/>key + TOTP]
        bak[(Backup target<br/>append-only)]
    end

    subgraph vlan[Separate VLAN]
        pc[Windows PC]
        ki[Local language model]
        pc --- ki
    end

    lan --- dns
    lan --- wlc
    lan --- dc
    lan --- glpi
    lan --- cmk
    mac -->|SSH| gate
    gate -->|SSH, key only| fw
    tv -->|streaming, this device only| fw
    fw --> pc
    pc -->|inventory, results| sw
    pc -->|encrypted backups| bak

    classDef alt fill:#dbeafe,stroke:#1d4ed8,color:#111827
    classDef neu fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#111827
    class internet,router,lan,mac,fw,dns,wlc,dc,sw alt
    class tv,glpi,cmk,gate,bak,pc,ki neu
```

**Legend**

| Color | Meaning |
|---|---|
| 🟦 Blue, thin border | Previous state: network and servers |
| 🟩 Green, thick border | Newly added or newly integrated |

The PC sits in its own VLAN behind the firewall. From there it can only reach the
services it needs. The management interfaces of the hypervisor and the firewall are
not among them.

## Accounts and privileges

| Account | Purpose | Privileges |
|---|---|---|
| Everyday | Gaming, browser, applications | Standard user |
| Administration | Installations and system settings | Local administrator |
| Remote access | SSH only | Standard user, no local logon, temporary admin only |

If a program needs admin rights, User Account Control asks for the credentials of the
administration account. Malware started in the everyday account does not automatically
get access to the whole system.

## Hardening

| Area | Measure | Helps against |
|---|---|---|
| Boot | Secure Boot | Tampered boot loaders |
| Storage | BitLocker on all drives | Data access after theft or removal |
| Logon | Account lockout, automatic screen lock | Password guessing, access while away |
| Network | LLMNR and NetBIOS disabled | Spoofed name resolution and credential theft |
| Services | Print spooler and Autoplay disabled | Unnecessary attack surface |
| Defender | Cloud protection, network protection, blocking of unwanted apps | Malware and dangerous websites |
| Logging | Logons, process starts and PowerShell | Reconstructing what happened |
| Software | Unused programs removed | Vulnerabilities in software nobody needs |

Some of these settings can be checked quickly in PowerShell as administrator:

```powershell
# Secure Boot enabled?
Confirm-SecureBootUEFI

# Encryption per drive
Get-BitLockerVolume | Select-Object MountPoint, VolumeStatus, ProtectionStatus

# Defender status
Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled, AntivirusSignatureLastUpdated

# LLMNR disabled by policy? Expected: 0
Get-ItemPropertyValue 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Name EnableMulticast

# Who is a local administrator? (S-1-5-32-544 = Administrators group)
Get-LocalGroupMember -SID 'S-1-5-32-544'
```

The output from 23 December 2026 shows Defender, BitLocker and Secure Boot:

![Output: Defender active, both drives encrypted, Secure Boot enabled](bilder/schutzstatus.png)

All images on this page are real output from my PC, saved as images with sensitive parts
blacked out. The output is in German.

## Updates with approval

secwatch matches the software on the PC against advisories from the German BSI. The
process is the same as for the servers: no update from secwatch is installed without my
approval. Windows Update and Defender signatures keep running normally alongside it.

```mermaid
sequenceDiagram
    participant PC as Windows PC
    participant SW as secwatch
    participant BSI as BSI advisories
    participant Me

    PC->>SW: Programs, updates, protection status
    BSI->>SW: New advisories
    SW->>SW: Matching and update plan
    SW->>Me: Mail with plan and one-time link
    Me->>SW: Approval with password and TOTP
    SW->>SW: Sign the job
    PC->>SW: Fetch the job
    PC->>PC: Check signature, expiry and allowlist
    Note over PC: Next boot, before logon
    PC->>PC: Restore point, update, checks
    PC->>SW: Result
    SW->>Me: Result by mail
```

The agent on the PC runs with system privileges, so I kept it tightly restricted:

- **The PC opens the connection.** It fetches its jobs. No port has to be open on the PC
  for updates.
- **The other end is fixed.** The agent accepts one specific TLS certificate only. Each
  request is also protected with HMAC, a timestamp and a nonce.
- **Jobs are signed.** The PC only knows the public RSA key. Jobs with a wrong signature,
  expired jobs and jobs that already ran are rejected.
- **No free-form commands.** There are only fixed actions such as "update package X" or
  "update Defender". The PC checks them against its own list.

The top of the log shows the first job on 12 December 2026: restore point, Defender
update, three checks and a reboot, every step with return code 0. secwatch was
briefly unreachable right after the reboot, hence the connection error. Below are the regular inventory
reports.

![Log: update job with all steps and later inventory reports](bilder/secwatch-auftrag.png)

Simplified, the check of a job looks like this:

```powershell
$allowed = @(
    '\Awinget upgrade --id [A-Za-z0-9.+_-]+ --exact\z',
    '\Adefender update\z'
)

function Test-Job($job, $signatureValid, $done) {
    if (-not $signatureValid)             { return $false }
    if ($done -contains $job.Id)          { return $false }
    if ($job.ValidUntil -lt (Get-Date))   { return $false }
    foreach ($command in $job.Commands) {
        if (-not ($allowed | Where-Object { $command -cmatch $_ })) { return $false }
    }
    return $true
}
```

## Backup

The PC backs up personal files, saved games and application settings to the home server
with [restic](https://restic.net/).

- **Encrypted on the PC:** The backup target only receives encrypted data.
- **Append-only:** The [rest-server](https://github.com/restic/rest-server) runs with
  `--append-only`. The PC can add new snapshots but cannot delete old ones.
- **Cleanup on the server only:** The server removes old snapshots by fixed rules and
  then checks the repository.
- **Second location:** A copy of the encrypted repository is kept outside the home
  server.
- **Restore tested:** I have restored files as a test.

Ransomware on the PC could damage the current files, but it could not remove the older
backups.

Up to 23 December 2026, all 20 logged backups completed without errors:

![Log: latest restic backup and 20 successful runs](bilder/backup.png)

## Remote access via SSH

The PC accepts SSH only from the gateway in the homelab. I log in there with a key and
TOTP, and a second key is used for the connection to the PC. SSH encrypts the whole
connection.

### Access expires after two days

As an extra safeguard, access is valid for **48 hours** at most. After that I have to
confirm it again at the PC itself with the admin password.

```mermaid
flowchart LR
    ok[Confirmed at the PC<br/>with admin password] --> an[SSH access open]
    an --> frage{Older than<br/>48 hours?}
    frage -->|no| an
    frage -->|yes| aus[SSH service stopped<br/>firewall rule off]
    aus -->|new confirmation, on site only| ok
```

A scheduled task checks this regularly. Once the confirmation has expired, nobody can
reach the PC via SSH, not even with a valid key and TOTP. The remote access account
normally has no admin rights and cannot extend its own access. The check only runs while
the PC is on.

The log shows confirmation, reminder and shutdown:

![Log: SSH access confirmed, reminder, access shut down](bilder/ssh-ablauf.png)

### Temporary admin rights

For maintenance I can grant the remote account admin rights for two hours at the PC. A
scheduled task then removes them automatically.

## Streaming games to the TV

[Sunshine](https://github.com/LizardByte/Sunshine) on the PC and
[Moonlight](https://moonlight-stream.org/) at the TV make it possible to stream games
within the home network. The PC and the TV are in separate networks though, so the
firewall blocks the connection at first.

Instead of merging the networks, OPNsense has a port forward:

| Source | Destination | Service | Action |
|---|---|---|---|
| Streaming box | Windows PC | Streaming ports only | Allow and log |
| Other devices in the home network | Windows PC | Streaming | Block |
| Internet | Windows PC | All | Block |

The Sunshine web interface is not exposed. The streaming box needs a fixed address so
that the rule keeps matching.

## Local AI for sensitive data

A language model with 14 billion parameters runs entirely on the graphics card using
[LM Studio](https://lmstudio.ai/). A small extension lets it search my notes. It cannot
change existing notes and only creates new ones in an inbox folder.

How I detect sensitive data and replace it with placeholders before using large cloud
models is described in a separate repo (German):
[lokale-ki-datenschutz](https://github.com/Lukasobr06/lokale-ki-datenschutz).

I am still at the beginning with this. The plan is to split the work:

| Task | Model | Reason |
|---|---|---|
| Personal notes and documents | Local | Content stays on my own machine |
| General questions, larger technical tasks | Cloud | Larger models, better results |

The local model makes more mistakes than the large ones. In a small test with 17
questions about my notes it got one wrong. I check important answers against the source.

## What went wrong

**NAT defeated the network separation.** The PC could still reach the hypervisor's
management interface from its VLAN. Because of NAT, the request appeared to come from
the firewall, and that address was allowed. The firewall now blocks this traffic
earlier, and its address is no longer on the allowlist.

**Defender reported a vulnerable driver.** It was not a virus. A processor tuning tool
had installed the WinRing0 driver. Signed but insecure drivers like this are also used
in attacks (Bring Your Own Vulnerable Driver). I removed the tool completely.

## What I learned

- **Inventory first:** A system that is not recorded will not be checked.
- **Uninstalling often beats updating:** I don't have to secure software I don't need.
- **Test the separation:** A rule is only finished once I have tried the forbidden path
  myself.
- **Start from the risk when granting rights:** Backup, remote access and the update agent
  each get only what they really need.
