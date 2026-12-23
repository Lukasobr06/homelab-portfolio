# Windows-PC absichern und ins Homelab einbinden

🇬🇧 [English version](README.en.md)

Mein privater Windows-PC ist vor allem zum Zocken da. Trotzdem sollte er sich
ungefähr so verhalten wie ein verwalteter Rechner in einer Firma: getrennte Konten,
Verschlüsselung, zentrale Backups, geregelter Fernzugriff und Updates mit Freigabe.
Eine Domäne wollte ich dafür nicht dauerhaft laufen lassen, deshalb läuft alles über
lokale Richtlinien und mein Homelab.

Adressen, Ports, Versionen, Zeiten und Kontonamen fehlen hier absichtlich. Die
Codebeispiele enthalten nur Platzhalter.

## Auslöser

Anfang Dezember 2026 wurde CVE-2026-125690 bekannt, eine kritische Lücke in
TeamViewer mit CVSS 10.0. Beim Aufräumen fand ich auf meinem PC eine betroffene
Version. [secwatch](../secwatch/README.md) hatte nichts gemeldet, weil bis dahin nur
die Server im Inventar standen. Ich habe TeamViewer deinstalliert und den PC danach
in die Prüfung aufgenommen.

- [BSI/CERT-Bund: WID-SEC-2026-5042](https://wid.cert-bund.de/portal/wid/securityadvisory?name=WID-SEC-2026-5042)
- [TeamViewer: TV-2026-1017](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)

## Überblick

```mermaid
flowchart TB
    internet((Internet)) --- router[Heimrouter]
    router --- lan[Heimnetz]
    lan --- mac[Verwaltungsgerät]
    lan --- tv[Streaming-Box<br/>am Fernseher]
    lan --- fw{OPNsense<br/>Firewall}

    subgraph host[Homeserver mit Proxmox]
        dns[AdGuard Home]
        wlc[UniFi Controller]
        dc[Windows Server<br/>Domain Controller]
        sw[secwatch]
        glpi[GLPI<br/>Tickets, Inventar]
        cmk[Checkmk<br/>Überwachung]
        gate[SSH-Zugangsserver<br/>Schlüssel + TOTP]
        bak[(Backup-Ziel<br/>nur anhängen)]
    end

    subgraph vlan[Eigenes VLAN]
        pc[Windows-PC]
        ki[Lokales Sprachmodell]
        pc --- ki
    end

    lan --- dns
    lan --- wlc
    lan --- dc
    lan --- glpi
    lan --- cmk
    mac -->|SSH| gate
    gate -->|SSH nur mit Schlüssel| fw
    tv -->|Streaming, nur dieses Gerät| fw
    fw --> pc
    pc -->|Inventar, Ergebnisse| sw
    pc -->|verschlüsselte Backups| bak

    classDef alt fill:#dbeafe,stroke:#1d4ed8,color:#111827
    classDef neu fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#111827
    class internet,router,lan,mac,fw,dns,wlc,dc,sw alt
    class tv,glpi,cmk,gate,bak,pc,ki neu
```

**Legende**

| Farbe | Bedeutung |
|---|---|
| 🟦 Blau, dünner Rahmen | Bisheriger Stand: Netzwerk und Server |
| 🟩 Grün, dicker Rahmen | Neu dazugekommen oder neu eingebunden |

Der PC steht in einem eigenen VLAN hinter der Firewall. Von dort erreicht er nur die
Dienste, die er braucht. Die Verwaltungsoberflächen von Hypervisor und Firewall
gehören nicht dazu.

## Konten und Rechte

| Konto | Zweck | Rechte |
|---|---|---|
| Alltag | Zocken, Browser, Programme | Standardbenutzer |
| Verwaltung | Installationen und Systemeinstellungen | Lokaler Administrator |
| Fernzugriff | Nur SSH | Standardbenutzer, keine lokale Anmeldung, Admin nur auf Zeit |

Braucht ein Programm Admin-Rechte, fragt die Benutzerkontensteuerung nach den
Zugangsdaten des Verwaltungskontos. Schadsoftware, die im Alltagskonto startet, hat
damit nicht automatisch Zugriff auf das ganze System.

## Härtung

| Bereich | Maßnahme | Wogegen sie hilft |
|---|---|---|
| Start | Secure Boot | Manipulierte Bootloader |
| Datenträger | BitLocker auf allen Laufwerken | Datenzugriff bei Diebstahl oder Ausbau |
| Anmeldung | Kontosperre nach Fehlversuchen, automatische Bildschirmsperre | Ausprobieren von Passwörtern, Zugriff in Abwesenheit |
| Netzwerk | LLMNR und NetBIOS deaktiviert | Gefälschte Namensauflösung und Abgreifen von Anmeldedaten |
| Dienste | Druckwarteschlange und Autoplay deaktiviert | Unnötige Angriffsfläche |
| Defender | Cloud-Schutz, Netzwerkschutz, Schutz vor unerwünschten Apps | Schadsoftware und gefährliche Webseiten |
| Protokolle | Anmeldungen, Prozessstarts und PowerShell | Nachvollziehen, was passiert ist |
| Software | Ungenutzte Programme entfernt | Lücken in Software, die niemand mehr braucht |

Einige Einstellungen lassen sich schnell in PowerShell als Administrator prüfen:

```powershell
# Secure Boot aktiv?
Confirm-SecureBootUEFI

# Verschlüsselung je Laufwerk
Get-BitLockerVolume | Select-Object MountPoint, VolumeStatus, ProtectionStatus

# Zustand von Defender
Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled, AntivirusSignatureLastUpdated

# LLMNR per Richtlinie aus? Erwartet: 0
Get-ItemPropertyValue 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Name EnableMulticast

# Wer ist lokaler Administrator? (S-1-5-32-544 = Gruppe der Administratoren)
Get-LocalGroupMember -SID 'S-1-5-32-544'
```

Die Ausgabe vom 23.12.2026 zeigt Defender, BitLocker und Secure Boot:

![Ausgabe: Defender aktiv, beide Laufwerke verschlüsselt, Secure Boot eingeschaltet](bilder/schutzstatus.png)

Alle Bilder auf dieser Seite sind echte Ausgaben von meinem PC, als Bild gespeichert und
an sensiblen Stellen geschwärzt.

## Updates mit Freigabe

secwatch gleicht den Softwarestand des PCs mit den Warnungen des BSI ab. Der Ablauf
ist derselbe wie bei den Servern: Ohne meine Freigabe wird kein Update aus secwatch
installiert. Windows Update und die Virensignaturen von Defender laufen daneben normal
weiter.

```mermaid
sequenceDiagram
    participant PC as Windows-PC
    participant SW as secwatch
    participant BSI as BSI-Warnungen
    participant Ich

    PC->>SW: Programme, Updates, Schutzstatus
    BSI->>SW: Neue Meldungen
    SW->>SW: Abgleich und Update-Plan
    SW->>Ich: Mail mit Plan und Einmal-Link
    Ich->>SW: Freigabe mit Passwort und TOTP
    SW->>SW: Auftrag signieren
    PC->>SW: Auftrag abholen
    PC->>PC: Signatur, Ablaufdatum und Erlaubnisliste prüfen
    Note over PC: Nächster Start, vor der Anmeldung
    PC->>PC: Wiederherstellungspunkt, Update, Prüfung
    PC->>SW: Ergebnis
    SW->>Ich: Ergebnis per Mail
```

Der Agent auf dem PC läuft mit Systemrechten. Deshalb habe ich ihn eng begrenzt:

- **Verbindung geht vom PC aus.** Der PC holt Aufträge ab. Für Updates muss auf ihm
  kein Port offen sein.
- **Gegenstelle ist festgelegt.** Der Agent akzeptiert nur ein bestimmtes
  TLS-Zertifikat. Jede Anfrage ist zusätzlich mit HMAC, Zeitstempel und Nonce
  gesichert.
- **Aufträge sind signiert.** Der PC kennt nur den öffentlichen RSA-Schlüssel.
  Aufträge mit falscher Signatur, abgelaufene und bereits ausgeführte Aufträge werden
  verworfen.
- **Keine freien Befehle.** Es gibt nur feste Aktionen wie "Paket X aktualisieren"
  oder "Defender aktualisieren". Der PC prüft sie gegen seine eigene Liste.

Im Log ist oben der erste Auftrag vom 12.12.2026 zu sehen: Wiederherstellungspunkt,
Defender-Update, drei Prüfungen und Neustart, alle Schritte mit Rückgabewert 0. Direkt
nach dem Neustart war secwatch kurz nicht erreichbar, daher der Verbindungsfehler. Unten
stehen die laufenden Inventarmeldungen.

![Log: Update-Auftrag mit allen Schritten und spätere Inventarmeldungen](bilder/secwatch-auftrag.png)

Vereinfacht sieht die Prüfung eines Auftrags so aus:

```powershell
$erlaubt = @(
    '\Awinget upgrade --id [A-Za-z0-9.+_-]+ --exact\z',
    '\Adefender update\z'
)

function Test-Auftrag($auftrag, $signaturGueltig, $erledigt) {
    if (-not $signaturGueltig)                  { return $false }
    if ($erledigt -contains $auftrag.Id)        { return $false }
    if ($auftrag.GueltigBis -lt (Get-Date))     { return $false }
    foreach ($befehl in $auftrag.Befehle) {
        if (-not ($erlaubt | Where-Object { $befehl -cmatch $_ })) { return $false }
    }
    return $true
}
```

## Backup

Der PC sichert persönliche Dateien, Spielstände und Programmeinstellungen mit
[restic](https://restic.net/) auf den Homeserver.

- **Verschlüsselt auf dem PC:** Das Backup-Ziel bekommt nur verschlüsselte Daten.
- **Nur anhängen:** Der [rest-server](https://github.com/restic/rest-server) läuft mit
  `--append-only`. Der PC kann neue Stände anlegen, alte aber nicht löschen.
- **Aufräumen nur auf dem Server:** Alte Stände entfernt der Server nach festen
  Regeln und prüft danach das Repository.
- **Zweiter Ort:** Eine Kopie des verschlüsselten Repositorys liegt außerhalb des
  Homeservers.
- **Wiederherstellung getestet:** Dateien habe ich testweise zurückgespielt.

Ein Verschlüsselungstrojaner auf dem PC könnte also die aktuellen Dateien
beschädigen, die älteren Backups aber nicht entfernen.

Bis zum 23.12.2026 liefen alle 20 protokollierten Sicherungen ohne Fehler durch:

![Log: letzte Sicherung mit restic und 20 erfolgreiche Läufe](bilder/backup.png)

## Fernzugriff per SSH

Der PC nimmt SSH nur vom Zugangsserver im Homelab an. Dort melde ich mich mit
Schlüssel und TOTP an, danach geht es mit einem zweiten Schlüssel weiter zum PC.
SSH verschlüsselt dabei die gesamte Verbindung.

### Zugang läuft nach zwei Tagen ab

Als zusätzliche Sicherung gilt der Zugang höchstens **48 Stunden**. Danach muss ich ihn
direkt am PC mit dem Admin-Passwort neu bestätigen.

```mermaid
flowchart LR
    ok[Am PC mit<br/>Admin-Passwort bestätigt] --> an[SSH-Zugang offen]
    an --> frage{Älter als<br/>48 Stunden?}
    frage -->|nein| an
    frage -->|ja| aus[SSH-Dienst gestoppt<br/>Firewall-Regel aus]
    aus -->|neue Bestätigung nur vor Ort| ok
```

Eine geplante Aufgabe prüft das regelmäßig. Ist die Bestätigung abgelaufen, kommt per
SSH niemand mehr auf den PC, auch nicht mit gültigem Schlüssel und TOTP. Das Konto für
den Fernzugriff hat normalerweise keine Admin-Rechte und kann sich den Zugang nicht
selbst verlängern. Die Prüfung läuft nur, solange der PC an ist.

Im Protokoll sieht man Bestätigung, Hinweis und Abschaltung:

![Protokoll: SSH-Zugang bestätigt, Hinweis auf Ablauf, Zugang abgeschaltet](bilder/ssh-ablauf.png)

### Admin-Rechte nur auf Zeit

Für Wartung kann ich dem Fernzugriff am PC Admin-Rechte für zwei Stunden geben. Danach
nimmt eine geplante Aufgabe sie automatisch wieder weg.

## Am Fernseher zocken

Mit [Sunshine](https://github.com/LizardByte/Sunshine) auf dem PC und
[Moonlight](https://moonlight-stream.org/) am Fernseher lassen sich Spiele im Heimnetz
streamen. PC und Fernseher stehen aber in getrennten Netzen, also blockiert die
Firewall die Verbindung erst einmal.

Statt die Netze zusammenzulegen, gibt es in OPNsense eine Weiterleitung:

| Quelle | Ziel | Dienst | Aktion |
|---|---|---|---|
| Streaming-Box | Windows-PC | Nur die Ports für Streaming | Erlauben und protokollieren |
| Andere Geräte im Heimnetz | Windows-PC | Streaming | Blockieren |
| Internet | Windows-PC | Alle | Blockieren |

Die Weboberfläche von Sunshine ist nicht freigegeben. Damit die Regel dauerhaft
passt, braucht die Streaming-Box eine feste Adresse.

## Lokale KI für sensible Daten

Mit [LM Studio](https://lmstudio.ai/) läuft ein Sprachmodell mit 14 Milliarden
Parametern komplett auf der Grafikkarte. Über eine kleine Erweiterung kann es meine
Notizen durchsuchen. Bestehende Notizen darf es nicht ändern, neue legt es nur in
einem Eingangsordner ab.

Wie ich sensible Daten erkenne und vor der Nutzung großer Cloud-Modelle durch
Platzhalter ersetze, steht in einem eigenen Repo:
[lokale-ki-datenschutz](https://github.com/Lukasobr06/lokale-ki-datenschutz).

Ich stehe damit noch am Anfang. Geplant ist diese Aufteilung:

| Aufgabe | Modell | Grund |
|---|---|---|
| Persönliche Notizen und Dokumente | Lokal | Inhalte bleiben auf dem eigenen Rechner |
| Allgemeine Fragen, größere technische Aufgaben | Cloud | Größere Modelle, bessere Ergebnisse |

Das lokale Modell macht mehr Fehler als die großen. In einem kleinen Test mit 17
Fragen zu meinen Notizen lag es einmal daneben. Wichtige Antworten prüfe ich deshalb
an der Quelle nach.

## Was schiefging

**NAT hat die Netztrennung ausgehebelt.** Der PC kam aus seinem VLAN trotzdem an die
Verwaltungsoberfläche des Hypervisors. Durch NAT sah die Anfrage dort so aus, als käme
sie von der Firewall, und deren Adresse war erlaubt. Jetzt blockiert die Firewall den
Zugriff schon vorher, und ihre Adresse steht nicht mehr auf der Erlaubnisliste.

**Defender meldete einen verwundbaren Treiber.** Es war kein Virus. Ein Tuning-Tool für
den Prozessor hatte den Treiber WinRing0 mitgebracht. Solche signierten, aber
unsicheren Treiber werden auch für Angriffe genutzt (Bring Your Own Vulnerable
Driver). Ich habe das Tool komplett entfernt.

## Was ich gelernt habe

- **Inventar zuerst:** Ein System, das nicht erfasst ist, wird auch nicht geprüft.
- **Deinstallieren ist oft besser als aktualisieren:** Software, die ich nicht brauche,
  muss ich auch nicht absichern.
- **Netztrennung testen:** Eine Regel ist erst fertig, wenn ich den verbotenen Weg
  selbst ausprobiert habe.
- **Rechte vom Risiko her denken:** Backup, Fernzugriff und Update-Agent bekommen jeweils
  nur das, was sie wirklich brauchen.
