# DNS Blocklist

Eine DNS-Blocklist für Pi-hole, AdGuard Home, Technitium, NextDNS und andere DNS-Filter.

## Was wird blockiert?

- **Werbung**: Adserver und Werbenetzwerke
- **Tracking & Analytics**: z. B. Adobe Analytics, Matomo-, Plausible-, Umami- und PostHog-Instanzen
- **Telemetrie & Fehlerberichte**: z. B. Sentry, Bugsnag und Telemetrie-Endpunkte verschiedener Anbieter
- **Verdächtige Domains**: zufällig generierte Domains (oft auf TLDs wie `.cyou` oder `.click`), die mit Malware, Phishing oder Spam in Verbindung stehen
- **Erwachsenen- und Glücksspielseiten** (teilweise)

## Format

Eine Domain pro Zeile, ohne IP-Präfix und ohne Adblock-Syntax.

## Einbinden

Die Raw-URL der Datei `dnsblocking.txt` als Blocklist in deinem DNS-Filter eintragen:

```
https://raw.githubusercontent.com/<DEIN-NAME>/<REPO-NAME>/main/dnsblocking.txt
```

### Anleitung für die FRITZ!Box

Wie du eine DNS-Blocklist in der FRITZ!Box einrichtest, erkläre ich Schritt für Schritt hier:
👉 [DNS-Blocklist in der FRITZ!Box einrichten](https://christopherteuchner.de/post.php?slug=dns-blocklist-anleitung)

## Hinweis zu Virenscannern

Die Datei enthält **nur Domainnamen als reinen Text** und keinen ausführbaren Code. Manche Virenscanner oder Hoster schlagen trotzdem Alarm, weil in der Liste bekannte Schadsoftware-Domains stehen. Das ist ein Fehlalarm, denn die Domains stehen hier, damit sie **blockiert** werden.

## Hinweis

Nutzung ohne Gewähr. Falls etwas zu viel blockiert wird, kannst du einzelne Domains in deinem DNS-Filter auf die Whitelist setzen.
