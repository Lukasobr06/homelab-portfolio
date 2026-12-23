# Homelab-Portfolio

[English version](README.en.md)

Mein Homelab zum Lernen und Ausprobieren: ein einzelner Virtualisierungs-Host, auf
dem Firewall, DNS-Filter, WLAN-Controller und eine Windows-Domäne laufen. Dieses
Repo beschreibt Aufbau und Entscheidungen. Alle Beispiel-Configs enthalten nur
Platzhalter, keine echten Werte.

## Überblick

| Komponente | Rolle | Umsetzung |
|---|---|---|
| Proxmox VE | Hypervisor für alle Dienste | Bare-Metal auf einem Mini-PC |
| OPNsense | Firewall und Router für das interne Segment | VM |
| AdGuard Home | DNS-Filter für das Heimnetz | LXC-Container |
| UniFi Network Application | Verwaltung der UniFi-Access-Points | Docker in einem LXC-Container |
| Windows Server | Domain Controller (Active Directory, DNS) | VM mit UEFI und TPM |
| secwatch | Prüft BSI-Warnungen gegen meine Systeme, Updates per Freigabe | LXC-Container, Cloudflare Tunnel |
| GLPI | Ticketsystem und Inventar zum Üben | LXC-Container |
| Checkmk | Überwachung von Servern und Diensten | LXC-Container |
| Windows-PC | Abgesicherter Client mit Backup und Update-Freigabe | Eigenes VLAN hinter OPNsense |

## Architektur

```mermaid
flowchart TB
    internet((Internet)) --- router[Heimrouter]
    router --- lan

    subgraph host[Proxmox-Host]
        lan[vmbr0<br/>LAN / Management]
        internal[vmbr1<br/>internes Segment, VLAN-aware]

        dns[AdGuard Home<br/>LXC]
        dc[Windows Server<br/>Domain Controller<br/>VM]
        opnsense[OPNsense<br/>VM]
        wlc[UniFi Controller<br/>LXC + Docker]

        lan --- dns
        lan --- dc
        lan ---|WAN| opnsense
        opnsense ---|LAN, VLAN-Trunk| internal
        lan --- wlc
        internal --- wlc
    end

    internal --- usbnic[USB-Netzwerkkarte]
    usbnic --- switch[Switch]
    switch --- ap[UniFi Access Points]
    switch --- clients[Arbeitsrechner / Testgeräte]
```

Der Host hat zwei Bridges:

- `vmbr0` hängt am Heimnetz. Darüber laufen Management, AdGuard, der Domain
  Controller und die WAN-Seite von OPNsense.
- `vmbr1` ist VLAN-aware und liegt auf einer zusätzlichen USB-Netzwerkkarte.
  Hier hängt ein internes Segment, das komplett hinter OPNsense liegt.

## Warum welche Komponente?

### Proxmox VE

Kostenlos, basiert auf Debian und kann sowohl VMs (KVM) als auch
Container (LXC) betreiben. Snapshots und Backups machen es leicht, Dinge kaputt zu
machen und wiederherzustellen, und genau dafür ist ein Homelab da.

### OPNsense

Eine echte Firewall-Distribution statt nur Regeln auf dem
Heimrouter. Ich wollte Routing, VLANs, Firewall-Regeln und DHCP so lernen, wie sie
auch in Firmennetzen vorkommen. Als VM lässt sich die Firewall per Snapshot sichern,
bevor ich Regeln ändere.

### AdGuard Home

Filtert Werbung und Tracking per DNS für alle Geräte im Netz, ohne
dass auf den Geräten etwas installiert werden muss. Ein schlanker LXC-Container
reicht dafür völlig aus.

### UniFi

Die Access Points brauchen einen Controller. Statt einer eigenen Hardware
läuft die UniFi Network Application als Docker-Container zusammen mit einer
separaten MongoDB in einem LXC. Der Container hängt an beiden Bridges, damit er die
Geräte im internen Segment erreicht.

### Windows Server

Im IT-Support arbeite ich täglich mit
Active Directory. Ein eigener DC erlaubt es, Benutzer, Gruppen, GPOs und
Domänenbeitritte gefahrlos auszuprobieren. Die VM nutzt UEFI, Secure Boot und ein
virtuelles TPM wie ein echter, aktueller Server.

## Was ich gelernt habe

Am meisten gebracht hat mir das Netzwerk. Mit Bridges, VLAN-Trunks und getrennten
Segmenten hatte ich vorher nur in der Theorie zu tun, jetzt kann ich den Weg eines Pakets
bis ins Internet nachvollziehen.

Ein paar Dinge, über die ich beim Aufbau gestolpert bin:

- Docker läuft in unprivilegierten LXC-Containern nur mit `nesting` und `keyctl`.
- Windows unter KVM braucht beim Setup die VirtIO-Treiber, sonst findet es keine Platte.
- Für Firewall und Windows nehme ich VMs, für DNS-Filter und Controller reicht LXC.
- Die Datenbank vom UniFi-Controller hängt in einem eigenen Docker-Netz und ist von außen
  nicht erreichbar.

Die echten Configs liegen versioniert in einem privaten Repo, hier stehen nur bereinigte
Beispiele.

## secwatch: Sicherheitswarnungen automatisch abarbeiten

Jeden Tag werden die Warnmeldungen des BSI mit dem Softwarestand aller Systeme
abgeglichen. Ist etwas betroffen, kommt ein geprüfter Update-Plan per Mail, den ich
vom Handy freigebe, ohne offenen Port, mit Snapshot und automatischem Rollback.

Mehr dazu: [Ablauf und Sicherheitskonzept](secwatch/README.md)

## Windows-PC: absichern und einbinden

Getrennte Konten, BitLocker, Backups ohne Löschrecht, SSH mit 2FA und Updates nur nach
Freigabe. Dazu Game-Streaming über Netzgrenzen und ein lokales Sprachmodell.

Mehr dazu: [Aufbau und Maßnahmen](windows-pc/README.md)

## Beispiel-Configs

Alle Werte sind Platzhalter (`192.168.X.X`, `example.local`, `<PASSWORT>` usw.).

| Datei | Inhalt |
|---|---|
| [`examples/network-interfaces.example`](examples/network-interfaces.example) | Netzwerk des Proxmox-Hosts mit zwei Bridges |
| [`examples/lxc-docker.conf.example`](examples/lxc-docker.conf.example) | Unprivilegierter LXC-Container mit Docker-Unterstützung |
| [`examples/vm-windows-dc.conf.example`](examples/vm-windows-dc.conf.example) | Windows-VM mit UEFI, TPM und VirtIO |
| [`examples/vm-opnsense.conf.example`](examples/vm-opnsense.conf.example) | Firewall-VM mit WAN und VLAN-Trunk |
| [`examples/unifi-compose.example.yml`](examples/unifi-compose.example.yml) | UniFi Network Application mit MongoDB |
