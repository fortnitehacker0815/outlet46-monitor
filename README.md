# Outlet46 Monitor

Überwacht den kompletten Katalog von **outlet46.de** (rund 4.000 Artikel) **alle 30 Minuten** und meldet:

| Ereignis | Bedeutung | Push standardmäßig |
|---|---|---|
| 🆕 Neu | Artikel neu im Shop | ✅ |
| 📉 Preis gesenkt | Verkaufspreis gesunken | ✅ |
| ✅ Wieder da | Artikel war weg und ist wieder gelistet (mit Preisvergleich) | ✅ |
| 📈 Preis erhöht | Verkaufspreis gestiegen | – (nur Dashboard) |
| 🗑️ Nicht mehr gelistet | Ausverkauft oder entfernt | – (nur Dashboard) |
| 🏷️ UVP geändert | Streichpreis geändert, Preis gleich | – (nur Dashboard) |

**So funktioniert es (seit Dezember 2026):** Outlet46 zeigt auf Kategorieseiten nur noch 12 Artikel
pro Seite. Den ganzen Katalog darüber abzurufen, wäre zu viel. Der Monitor kombiniert deshalb drei Quellen:

1. **Sitemap** (2 Abrufe): vollständige Liste aller gelisteten Artikel. Daraus ergibt sich, was neu ist und was verschwunden ist.
2. **Neueste Seiten** (erste 3 Seiten jeder Kategorie, ca. 30 Abrufe): Neue Artikel stehen dort oben,
   mit Preis, UVP, Marke und Größen. So werden Neuheiten sofort erkannt, auch bevor sie in der Sitemap stehen.
3. **Produktseiten reihum** (200 pro Lauf, einstellbar über die Variable `PRODUCT_BUDGET`): Sie aktualisieren Preise
   und Verfügbarkeit aller übrigen Artikel. Jeder Artikel wird etwa alle 20 Läufe geprüft, also gut zweimal täglich.

Ein Lauf dauert ca. 3–5 Minuten. Gestartet wird er alle 30 Minuten über cron-job.org, der GitHub-Zeitplan dient als Reserve.

---

## Einrichtung (wie beim SirPlus-Monitor)

1. **Repository anlegen:** Auf GitHub oben rechts „+“ → „New repository“ wählen.
   Als Namen `outlet46-monitor` eintragen, **Public** auswählen und auf „Create repository“ klicken.
2. **Dateien hochladen:** Auf den Link „uploading an existing file“ klicken.
   Im Finder **Cmd + Shift + .** drücken, damit `.github` sichtbar wird.
   Dann `.github`, `docs`, `scraper` und `README.md` ins Browserfenster ziehen und auf „Commit changes“ klicken.
3. **Dashboard einschalten:** Settings → Pages → Branch `main`, Ordner `/docs` → Save.
   Danach ist das Dashboard unter `https://DEINNAME.github.io/outlet46-monitor/` erreichbar.
4. **Push-Benachrichtigung:** Settings → Secrets and variables → Actions → New repository secret anlegen:
   `NTFY_TOPIC` = dein ntfy-Kanal.
   - Derselbe Kanal wie bei SirPlus: Alles landet in einem Kanal. Die Überschrift zeigt, von welchem Shop die Meldung kommt.
   - Ein neuer Kanal (z. B. `outlet46-…`): Du kannst die Meldungen in der ntfy-App getrennt stummschalten.
5. **Starten:** Actions → „Outlet46 Monitor“ → „Run workflow“. Der erste Lauf legt nur den Ausgangsstand an.

### Optionale Einstellungen (Reiter *Variables*)

| Variable | Beispiel | Wirkung |
|---|---|---|
| `NOTIFY_TYPES` | `new,price_drop` | Nur diese Ereignisse pushen (Standard: `new,price_drop,back_in_stock`) |
| `MIN_PRICE_CHANGE_PCT` | `10` | Preissenkungen unter 10 % nicht pushen |
| `MIN_DISCOUNT_PCT` | `70` | Neue Artikel nur pushen, wenn sie mindestens 70 % unter UVP liegen |

Bei Outlet46 kommen täglich viele neue Artikel dazu. Wenn dir das zu viele Push-Nachrichten sind,
helfen `MIN_DISCOUNT_PCT` und `MIN_PRICE_CHANGE_PCT`. Im Dashboard erscheint trotzdem alles.

---

**Push-Nachrichten:** Jede einzelne Änderung kommt als eigene Nachricht mit Produktbild, nie gesammelt. Ein Tipp darauf öffnet direkt die Produktseite. Bei vielen Änderungen auf einmal werden die Nachrichten in ruhigem Tempo nacheinander verschickt (ca. 1 pro Sekunde, ab der 50. ca. alle 5 Sekunden), damit ntfy keine verwirft. Die wichtigsten (größte Preissenkung, höchster Rabatt) kommen zuerst.

## Dashboard
- **Neuigkeiten:** Alle Änderungen chronologisch, filterbar. Was seit deinem letzten Besuch neu ist, ist blau markiert.
- **Neu im Shop:** Artikel, die in den letzten 14 Tagen neu erkannt wurden.
- **Top-Rabatte:** Sortiert nach Ersparnis gegenüber UVP, mit Kategorie-Filter.
- **Günstigste:** Der billigste Artikel steht oben, ebenfalls mit Kategorie-Filter.
- **Alle Produkte:** Sortierbare Tabelle mit Suche nach Artikel, Marke oder Größe.
- Ein Klick auf einen Artikel öffnet direkt die Produktseite im Shop. Nicht verfügbare Artikel werden ausgeblendet.

## Technische Hinweise
- Der Monitor hält sich an die robots.txt des Shops. Er liest nur die Sitemap, normale Kategorie- und
  Produktseiten, nutzt keine interne Schnittstelle und keine Suche oder Filter.
- **Schutz vor Fehlalarmen:** Ist die Sitemap unvollständig (unter der Hälfte des bisherigen Bestands) oder
  liefern zu viele Produktseiten Fehler, bricht der Lauf ab, ohne etwas zu melden.
  Dasselbe passiert, wenn insgesamt plötzlich über 20 % der Artikel fehlen.
- **Flacker-Schutz:** Ein Artikel gilt erst als „nicht mehr gelistet“, wenn er zwei Läufe hintereinander fehlt.
  So lösen kurz reservierte Artikel oder eine verschobene Seitenaufteilung keine falschen „Wieder da“-Meldungen aus.
- Artikel mit 0,00 € (Datenfehler im Shop) werden ignoriert.
- Interne No-Name-Marken des Shops (z. B. „O46BPX (MB1)“) heißen im Dashboard „Outlet46 No-Name“.
- Ändert der Shop sein Design, kann das Auslesen fehlschlagen. Dann bricht der Lauf ab, statt
  Unsinn zu melden, und in GitHub unter „Actions“ erscheint ein rotes ✗. In diesem Fall muss der
  Parser in `scraper/monitor.py` angepasst werden.
