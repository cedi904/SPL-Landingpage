# SPL Titelsponsoring – Landingpage

Statische, selbstständige Landingpage (`index.html`) für das SPL-Titelsponsoring-Pitchdeck.
Alle 12 vom Code benötigten Bilder sind vollständig und korrekt benannt im `images/`-Ordner enthalten.

## Enthaltene Bilder

**Aktiv im Code verwendet:**

- `logo-spl.png`
- `06_sprungwurf-hoch-konzentriert.jpg`
- `08_spielszene-volle-raenge.jpg`
- `05_sprungwurf-duell-abwehr.jpg`
- `01_publikum-familien-fanshirts.jpg`
- `02_teamjubel-meistertitel.jpg`
- `meisterinnen-pokal.jpg`
- `torwurf-sprung.jpg`
- `zweikampf-winterthur-zug-1.jpg`
- `spielerinnen-jubel.jpg`
- `karte-schweiz.png`
- `PD_PB.png`
- `era-baumann-1.jpg`, `era-baumann-2.png`, `era-baumann-3.jpg`
- `karin-weigelt.jpg`
- `fabiola-hostettler.jpg`

**Zusätzlich mitgeliefert, aktuell nicht im Code verwendet** (für spätere Anpassungen):

- `zweikampf-tor-sponsoren.jpg`
- `zweikampf-winterthur-zug-2.jpg`
- `zweikampf-zuschauer.jpg`
- `trainerteam-ersatzbank.jpg`

## Auf GitHub veröffentlichen (GitHub Pages)

1. **Neues Repository erstellen**
   Auf [github.com/new](https://github.com/new) ein neues Repository anlegen (z. B. `spl-titelsponsoring`).
   Für GitHub Pages auf kostenlosen Accounts muss das Repo **public** sein.

2. **Dateien hochladen**
   Diesen gesamten Ordnerinhalt (`index.html` + `images/`-Ordner) hochladen — per Drag & Drop
   im Browser (Repo-Seite → "Add file" → "Upload files") oder per Git:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: SPL Titelsponsoring Landingpage"
   git branch -M main
   git remote add origin https://github.com/<dein-username>/spl-titelsponsoring.git
   git push -u origin main
   ```

3. **GitHub Pages aktivieren**
   Im Repository unter **Settings → Pages**:
   - "Source" auf **Deploy from a branch** stellen
   - Branch: **main**, Ordner: **/ (root)**
   - Speichern

4. **Fertig**
   Nach 1–2 Minuten ist die Seite erreichbar unter:
   `https://<dein-username>.github.io/spl-titelsponsoring/`

## Hinweise

- Alle Bildpfade im HTML sind **relativ** (`images/...`) — solange der `images/`-Ordner
  im selben Verzeichnis wie `index.html` bleibt, funktioniert das Deployment unverändert.
- Eigene Domain möglich über "Custom domain" in den Pages-Einstellungen (CNAME-Eintrag beim
  Domain-Provider nötig).
- Änderungen künftig einfach per neuem Commit/Push aktualisieren — GitHub Pages baut
  automatisch neu.
