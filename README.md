# Cadence – Landingpage

Einzelne statische Seite ohne Build-Schritt. Öffnen: `index.html` im Browser.

## Dateien
- `index.html` – die Landingpage (Frühzugang-Formular, Funktionen, Klick-Tour, Fragen)
- `impressum.html`, `datenschutz.html` – Platzhalter, vor dem Livegang ausfüllen

## Vor dem Livegang
1. **Formular verbinden:** In `index.html` die Konstante `FORM_ENDPOINT` auf die Adresse des Formular-Dienstes (zum Beispiel Formspree) setzen. Bis dahin zeigt das Formular „noch nicht aktiv“.
2. **Impressum und Datenschutz** mit echten Angaben füllen und prüfen.
3. **`noindex`** in allen drei Dateien entfernen, damit Suchmaschinen die Seite finden.
4. **Aussagen prüfen:** Tarif für das Claude-Konto, Preise, Datenschutz-Aussagen in den Fragen.
5. Hosting festlegen (GitHub Pages geht bei privaten Repos nur mit bezahltem Plan).

## Regeln
- Keine persönlichen Daten: Beispiele sind erfunden. Keine echten Screenshots oder Kalendereinträge ins Repo legen, auch nicht in ein privates Repo.
- Verknüpfungen nur nennen, die es wirklich gibt. Geplantes steht unter „Bald“.
- Kein CRM auf der Seite.
