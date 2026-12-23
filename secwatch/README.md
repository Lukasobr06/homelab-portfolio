# secwatch: BSI-Warnungen automatisch prüfen und Fixes per Freigabe einspielen

[English version](README.en.md)

Von großen Sicherheitslücken habe ich früher eher zufällig gelesen. Das wollte ich
ändern. secwatch prüft
deshalb jeden Tag die Warnmeldungen des BSI (WID / CERT-Bund) gegen den
tatsächlichen Softwarestand meines Homelabs. Ist ein System betroffen, bekomme ich
einen fertigen Update-Plan per Mail und kann ihn mit einem Klick freigeben, auch
vom Handy und von unterwegs.

Der Code selbst bleibt privat. Hier beschreibe ich Ablauf, Sicherheitskonzept und
was ich dabei gelernt habe. Alle Namen, Adressen und IDs sind Platzhalter.

## Ablauf

```mermaid
flowchart TB
    bsi[(BSI-Warnmeldungen<br/>RSS)] --> check
    inv[Inventar<br/>Softwarestand je System] --> check

    subgraph ct[secwatch-Container]
        check[Täglicher Check<br/>Meldung gegen Inventar] -->|betroffen| llm[KI erstellt Update-Plan<br/>ohne Tools, nur Text]
        llm --> allow{Erlaubnisliste<br/>ok?}
        allow -->|nein| drop[verworfen + Hinweis]
        allow -->|ja| mail[Mail mit Einmal-Link]
        web[Freigabeseite<br/>Passwort + TOTP]
        run[Runner<br/>prüft Plan-Hash, Alter, Liste]
        report[Ergebnis-Mail]
    end

    mail --> phone((Ich am Handy))
    phone -->|Cloudflare Access<br/>+ Einmal-PIN| tunnel[Cloudflare Tunnel<br/>kein offener Port]
    tunnel --> web
    web -->|Freigabe| run
    run -->|ein Befehl pro Aufruf| wrapper[Wrapper auf dem Host<br/>eigene Erlaubnisliste]
    wrapper --> snap[Snapshot] --> cmd[Update] --> verify[Prüfschritte<br/>+ Versionsvergleich]
    verify -->|Fehler| rollback[Rollback auf Snapshot]
    verify --> report
    rollback --> report
```

1. Ein eingeschränkter Zugang liest regelmäßig aus, welche Pakete und
   Versionen auf Host, Firewall und Containern laufen.
2. Neue BSI-Meldungen werden mit dem Inventar verglichen. Beim Host
   zählt eine Meldung nur, wenn es wirklich ein Paket-Update gibt.
3. Für jedes betroffene System schreibt eine KI einen Update-Plan als JSON.
   Sie bekommt die Meldung nur als Datenblock und hat keine Tools, kann also
   nichts selbst ausführen.
4. Jeder Befehl im Plan muss vollständig auf ein festes Muster
   passen, Shell-Zeichen sind gar nicht erst erlaubt. Alles andere wird verworfen.
5. Ich bekomme den Plan per Mail mit einem Link, der nur
   einmal und nur 24 Stunden gilt. Die Seite ist nicht direkt im Internet, sondern
   nur über einen Cloudflare Tunnel mit vorgeschaltetem Login erreichbar. Danach
   kommen noch Passwort und TOTP.
6. Erst nach der Freigabe läuft der Plan, Befehl für Befehl über
   einen Wrapper auf dem Host. Vorher wird ein Snapshot angelegt, danach geprüft.
7. Das Ergebnis kommt wieder per Mail. Braucht der Host einen Neustart,
   gibt es dafür einen eigenen Plan mit eigener Freigabe.

## Sicherheitskonzept

Ein Werkzeug, das Updates einspielen darf, ist selbst ein lohnendes Ziel. Deshalb
hat jede Stufe ihre eigene Grenze:

| Risiko | Gegenmaßnahme |
|---|---|
| Manipulierte Meldung will die KI zu etwas Bösem überreden (Prompt Injection) | KI ohne Tools, Meldung nur als Daten, Plan muss durch die Erlaubnisliste. Im Test wurde eine eingeschleuste Anweisung ignoriert und als verdächtig markiert. |
| Freigabeseite aus dem Internet angreifbar | Kein offener Port am Router. Zugriff nur über Cloudflare Tunnel + Access (Einmal-PIN an eine Adresse), dann Passwort (argon2id) und TOTP. |
| Link abgefangen oder Plan nachträglich geändert | Einmal-Link mit Ablaufzeit, gespeichert wird nur der Hash. Die Entscheidung enthält den SHA-256 des Plans, den ich gesehen habe. Passt er nicht mehr, läuft nichts. |
| Container wird übernommen und greift den Host an | Der SSH-Schlüssel ist auf Absender und einen festen Befehl beschränkt. Der Wrapper führt pro Aufruf genau einen Befehl ohne Shell aus und prüft gegen seine eigene Kopie der Erlaubnisliste, die dem Container nicht gehört. |
| Update legt die Firewall lahm | Snapshot vorher, danach prüft ein Watchdog von innen, ob Internet zurückkommt. Wenn nicht: automatischer Rollback. |
| Update schlägt still fehl | Versionsvergleich vorher/nachher. Bleibt die Version gleich, obwohl die Firmware einen Fehler meldet, gilt der Plan als fehlgeschlagen. |
| Mails verraten zu viel über das Netz | Ein Filter entfernt vor jedem Versand IP-Adressen und Hostnamen. |
| Zugangsdaten auf der Platte | Keine Klartext-Dateien: Secrets liegen verschlüsselt als `systemd-creds` und werden nur dem jeweiligen Dienst bereitgestellt. |

## Testlauf

Bevor secwatch echte Updates einspielen durfte, gab es einen Trockenlauf-Modus:
eine erfundene Meldung durchläuft die ganze Kette, bei der Freigabe laufen aber nur
die Prüfschritte. Darin steckte absichtlich eine eingeschleuste Anweisung, um die
Grenze zwischen Daten und Befehlen zu testen.

## Was ich gelernt habe

Ein gescheitertes Firmware-Upgrade wurde am Anfang als erfolgreich gemeldet. Seitdem zählt
nur noch der Versionsvergleich.

Bei einer großen PHP-Lücke im Oktober 2026 hat secwatch zuerst nichts gemeldet, weil PHP
auf der Firewall gar nicht erfasst war. Gefunden habe ich es von Hand. Jetzt steht PHP im
Inventar, und das Update lief danach normal als Plan mit Freigabe.

Der KI-Teil darf nur Vorschläge schreiben. Prüfen und ausführen machen andere Teile, damit
eine falsche oder manipulierte Antwort keinen Schaden anrichtet.

Außerdem habe ich viel mit systemd gemacht. Timer, Path-Units, Sandboxing und
verschlüsselte Credentials haben mir einiges an eigenem Code gespart.

## Beispiel

[`allowlist.example.py`](allowlist.example.py) zeigt das Prinzip der Erlaubnisliste
mit Platzhaltern.
