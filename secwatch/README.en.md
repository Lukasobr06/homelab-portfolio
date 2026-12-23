# secwatch: automatic BSI advisory checks and approved patching

[Deutsche Version](README.md)

I used to hear about major vulnerabilities more or less by chance and wanted to change
that. secwatch checks the advisories of the
German Federal Office for Information Security (BSI, WID / CERT-Bund) every day
against the actual software versions in my homelab. If a system is affected, I get
a ready-made update plan by mail and can approve it with one click, even from my
phone.

The code itself stays private. This page describes the flow, the security design
and what I learned. All names, addresses and IDs are placeholders.

## Flow

```mermaid
flowchart TB
    bsi[(BSI advisories<br/>RSS)] --> check
    inv[Inventory<br/>software per system] --> check

    subgraph ct[secwatch container]
        check[Daily check<br/>advisory vs. inventory] -->|affected| llm[AI drafts update plan<br/>no tools, text only]
        llm --> allow{Allowlist<br/>ok?}
        allow -->|no| drop[discarded + notice]
        allow -->|yes| mail[Mail with one-time link]
        web[Approval page<br/>password + TOTP]
        run[Runner<br/>checks plan hash, age, list]
        report[Result mail]
    end

    mail --> phone((Me on my phone))
    phone -->|Cloudflare Access<br/>+ one-time PIN| tunnel[Cloudflare Tunnel<br/>no open port]
    tunnel --> web
    web -->|approve| run
    run -->|one command per call| wrapper[Wrapper on the host<br/>own allowlist]
    wrapper --> snap[Snapshot] --> cmd[Update] --> verify[Checks<br/>+ version compare]
    verify -->|failure| rollback[Roll back to snapshot]
    verify --> report
    rollback --> report
```

1. A restricted account regularly reads which packages and versions
   run on the host, the firewall and the containers.
2. New advisories are compared with the inventory. For the host, an
   advisory only counts if a package update actually exists.
3. For each affected system an AI writes an update plan as JSON. It gets
   the advisory as plain data and has no tools, so it cannot execute anything.
4. Every command must fully match a fixed pattern; shell characters
   are rejected outright.
5. The link works once and for 24 hours. The page is not
   exposed directly but only via a Cloudflare Tunnel with a login in front, followed
   by password and TOTP.
6. Only after approval, command by command through a wrapper on the
   host. Snapshot first, checks afterwards.
7. The result arrives by mail. If the host needs a reboot, that is a
   separate plan with its own approval.

## Security design

| Risk | Mitigation |
|---|---|
| A crafted advisory tries to talk the AI into something malicious (prompt injection) | AI without tools, advisory as data only, plan must pass the allowlist. In testing an injected instruction was ignored and flagged. |
| Approval page attacked from the internet | No open port on the router. Access only via Cloudflare Tunnel + Access (one-time PIN to a single address), then password (argon2id) and TOTP. |
| Link intercepted or plan changed afterwards | One-time link with expiry, only its hash is stored. The decision contains the SHA-256 of the plan I saw; if it no longer matches, nothing runs. |
| Container compromised and used against the host | SSH key restricted to source and a forced command. The wrapper runs exactly one command per call without a shell and checks it against its own copy of the allowlist. |
| Update breaks the firewall | Snapshot first, then a watchdog checks from inside whether internet comes back. If not: automatic rollback. |
| Update fails silently | Version compare before/after. If the firmware reports an error and the version is unchanged, the plan counts as failed. |
| Mails reveal network details | A filter strips IP addresses and hostnames before sending. |
| Credentials on disk | No plaintext files: secrets are stored encrypted as `systemd-creds` and only handed to the service that needs them. |

## Dry run

Before secwatch was allowed to apply real updates, a dry-run mode pushed a fake
advisory through the whole chain; on approval only the checks ran. The advisory
deliberately contained an injected instruction to test the boundary between data
and commands.

## What I learned

A failed firmware upgrade was reported as successful at first. Since then only the version
compare counts.

When a major PHP vulnerability came out in October 2026, secwatch reported nothing at first
because PHP on the firewall was not tracked. I found it by hand. PHP is in the inventory
now, and the update then went through as a normal approved plan.

The AI part may only write suggestions. Checking and executing is done by other parts, so a
wrong or manipulated answer does no damage.

I also worked a lot with systemd. Timers, path units, sandboxing and encrypted credentials
saved me quite a bit of custom code.

## Example

[`allowlist.example.py`](allowlist.example.py) shows the allowlist principle with
placeholders.
