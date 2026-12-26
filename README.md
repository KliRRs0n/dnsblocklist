# DNS Blocklist

DNS-Blockliste gegen Werbung, Tracking und verdächtige Domains, für die FRITZ!Box, Pi-hole, AdGuard Home, Technitium und andere DNS-Filter.

**Rund 200.900 Domains** · Stand: 2. Dezember 2026

## Schnellstart

Diese URL als Blockliste in deinem DNS-Filter eintragen:

```
https://raw.githubusercontent.com/KliRRs0n/dnsblocklist/main/dnsblocklist
```

## Was wird blockiert?

- **Werbung**: Adserver und Werbenetzwerke
- **Tracking & Analytics**: z. B. Adobe Analytics, Matomo-, Plausible-, Umami- und PostHog-Instanzen
- **Telemetrie & Fehlerberichte**: z. B. Sentry, Bugsnag und Telemetrie-Endpunkte verschiedener Anbieter
- **Verdächtige Domains**: zufällig generierte Domains, die mit Malware, Phishing oder Spam in Verbindung stehen
- **Erwachsenen- und Glücksspielseiten**: nur teilweise, kein Ersatz für einen Jugendschutzfilter

## Einrichten

### FRITZ!Box

1. **Heimnetz → Netzwerk → Netzwerkeinstellungen** öffnen und dort **Erweiterte Netzwerkeinstellungen ändern** wählen.
2. Auf der Registerkarte **DNS-Filter** die DNS-Filterlisten aktivieren.
3. **Filterliste hinzufügen** wählen, einen Namen vergeben und die URL von oben eintragen.
4. Mit **Übernehmen** speichern.

Den DNS-Filter gibt es nicht bei jedem Modell und jeder FRITZ!OS-Version.

👉 Ausführliche Anleitung: [DNS-Blocklist in der FRITZ!Box einrichten](https://christopherteuchner.de/post.php?slug=dns-blocklist-anleitung)

### Andere DNS-Filter

Die URL im Bereich für Blocklisten hinzufügen und die Listen danach aktualisieren. Der DNS-Filter muss eigene Listen per URL unterstützen.

## Etwas funktioniert nicht mehr?

Dann wird wahrscheinlich eine benötigte Domain blockiert. Gib sie in deinem DNS-Filter frei, in der FRITZ!Box unter **DNS-Filter → Domain-Ausnahmen → Erlaubt**.

Auch `sentry.io`, `bugsnag.com` und `plausible.io` stehen auf der Liste. Wenn du die Websites dieser Dienste selbst nutzt, musst du sie freigeben.

Fälschlich blockierte Domains kannst du gern als [Issue](https://github.com/KliRRs0n/dnsblocklist/issues) melden.

## Grenzen

- Werbung, die über dieselbe Domain wie der eigentliche Inhalt kommt, lässt sich per DNS nicht zuverlässig blockieren.
- Geräte und Apps mit eigenem DNS-Server umgehen den Filter.

## Format

Reine Textdatei mit einer Domain pro Zeile, ohne IP-Präfix und ohne Adblock-Syntax. Die erste Zeile ist ein Kommentar mit dem Titel.

## Hinweis zu Virenscannern

Die Datei enthält **nur Domainnamen als reinen Text** und keinen ausführbaren Code. Manche Virenscanner oder Hoster schlagen trotzdem Alarm, weil bekannte Schadsoftware-Domains in der Liste stehen. Das ist ein Fehlalarm, denn sie stehen dort, damit sie **blockiert** werden.

## Herkunft und Nutzung

Die Domains stammen aus frei verfügbaren Quellen im Internet. Du darfst diese Liste gern kostenlos nutzen.

## Haftung

Nutzung ohne Gewähr.
