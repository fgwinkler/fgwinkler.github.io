# fabiangwinkler.com

Persönliches Portfolio von Fabian G. Winkler. Reines HTML/CSS, gehostet über GitHub Pages.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette Seite |
| `impressum.html` | Impressum (Adresse noch eintragen) |
| `CNAME` | Verknüpft die Seite mit `fabiangwinkler.com` |
| `.nojekyll` | Sagt GitHub, dass kein Jekyll gebraucht wird |
| `assets/fabian.jpg` | Profilfoto (noch hinzufügen, quadratisch, mind. 800×800 px) |
| `assets/Lebenslauf_Fabian_Winkler.pdf` | Lebenslauf zum Download (noch hinzufügen) |

## Veröffentlichen

1. Auf GitHub ein neues **öffentliches** Repository mit dem Namen `fgwinkler.github.io` anlegen.
2. Alle Dateien aus diesem Ordner hochladen („Add file“ → „Upload files“), inklusive `CNAME` und `.nojekyll`.
3. Repository → **Settings** → **Pages** → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
4. Unter **Custom domain** `fabiangwinkler.com` eintragen und speichern.
5. Sobald der DNS-Check grün ist: **Enforce HTTPS** aktivieren.

## DNS bei IONOS

- A-Einträge `@`: 185.199.108.153 / .109.153 / .110.153 / .111.153 (bereits gesetzt)
- CNAME `www` → `fgwinkler.github.io`
- TXT `_github-pages-challenge-fgwinkler` → Code aus GitHub (Domain-Verifizierung, dauerhaft stehen lassen)
- MX-Einträge für E-Mail **nicht anfassen**
