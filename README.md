# mini-apps

Kleine private Web-Apps, getrennt vom antjoy-Projekt. Jede App liegt in einem eigenen Ordner mit `index.html`.

Adresse: https://antjoyapp.github.io/mini-apps/

| App | Ordner |
|---|---|
| Training | `training/` |

Neue App: Ordner anlegen, `index.html` hinein, Link in der Start-`index.html` ergänzen, auf einem eigenen Branch committen und per Pull Request nach `main` mergen. `main` ist geschützt (Ruleset): kein direkter Push, kein Force-Push, nicht löschbar. GitHub Pages veröffentlicht nach dem Merge etwa eine Minute später.

Auf dem iPhone (getestet 2026-10-27 mit Training): App-Adresse in Safari öffnen, z. B. `https://antjoyapp.github.io/mini-apps/training/`, dann Teilen → Zum Home-Bildschirm. Ab dann nur über das Symbol starten: Es hat einen eigenen Speicher, getrennt vom Safari-Tab. Mikrofon beim ersten Mal erlauben (Sprachsteuerung). Braucht weder Mac noch WLAN.

Hinweise:
- Das Repo ist öffentlich (GitHub Pages im Gratis-Tarif). Keine privaten Daten oder Schlüssel ablegen.
- Jede App speichert im Browser unter einem eigenen `localStorage`-Schlüssel, weil alle Apps dieselbe Adresse teilen.
- Lokal testen: `python3 -m http.server 8000` in diesem Ordner, dann `http://localhost:8000/`.
