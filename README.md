# knoxx-apps.github.io

Offizielle Webseite von **Knoxx Apps** und **KnoxxFit**, ausgeliefert über GitHub Pages (kostenlos):
https://knoxx-apps.github.io/

- Reines HTML/CSS, kein Build, keine Cookies, nichts von Dritten (Schrift liegt in `fonts/`).
- Sprachen: Deutsch und Englisch auf einer Seite (Knopf oben rechts, `?lang=en` erzwingt Englisch).
- Die App selbst, die Tester-Anmeldung und der KnoxxFit-Datenschutz bleiben auf dem Cloudflare-Worker
  (`https://knoxxfit.knoxxapps.workers.dev/app/`, `/testen`, `/datenschutz`) und werden hier nur verlinkt.
- Impressum und Datenschutz der Webseite liegen im Repo `arcknoxx/arcknoxx.github.io` (Rechtstexte nur dort pflegen).
- Screenshots kommen aus `knoxxfit-app/play-store/screenshots-2.0/` (verkleinert als WebP).

## Eigene Domain später (z. B. knoxxapps.de)
1. Domain kaufen, beim Anbieter DNS eintragen: `A`-Einträge auf 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 und `CNAME` für `www` auf `knoxx-apps.github.io`.
2. Datei `CNAME` mit dem Inhalt `knoxxapps.de` in dieses Repo legen (oder in Settings → Pages eintragen) und „Enforce HTTPS“ anhaken.
3. In `index.html`, `robots.txt` und `sitemap.xml` die Adresse `https://knoxx-apps.github.io/` ersetzen.
