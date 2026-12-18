# NordLingua – als App auf dein Handy

Dieses Projekt enthält alles, damit GitHub für dich zwei Dinge baut:

1. **Web-App** (läuft in Chrome, installierbar über „Zum Startbildschirm hinzufügen“) – Spracheingabe funktioniert, weil die Seite über https läuft.
2. **Android-App (APK)** mit nativer Spracherkennung – zum direkten Installieren.

Beides entsteht automatisch, du musst nichts kompilieren.

---

## Schritt 1 – Projekt auf GitHub anlegen (ca. 3 Minuten)

1. Auf **github.com** einloggen → oben **+** → **New repository**.
2. Name: `nordlingua` · Sichtbarkeit: **Public** (nötig, damit GitHub Pages kostenlos ist; deine Lernstände liegen nie dort, nur auf deinem Handy) → **Create repository**.
3. Auf der leeren Projektseite **„uploading an existing file“** antippen und diese Dateien auswählen:
   `index.html`, `manifest.webmanifest`, `sw.js`, `package.json`, `capacitor.config.json` und **alle `.png`-Dateien** → unten **Commit changes**.
4. Den Workflow anlegen: **Add file → Create new file**. Als Namen genau `.github/workflows/build.yml` eintippen (die Schrägstriche erzeugen die Ordner). Den kompletten Inhalt der Datei `build.yml` einfügen → **Commit changes**.

> Am Computer geht es auch per Drag & Drop des ganzen Ordners (inklusive des versteckten Ordners `.github`).

## Schritt 2 – Web-App freischalten (einmalig, 1 Minute)

1. Im Projekt: **Settings → Pages → Build and deployment → Source: „GitHub Actions“** auswählen.
2. Tab **Actions** → links **„NordLingua bauen“** → **Run workflow** (grüner Knopf).
3. Nach ca. 1–2 Minuten ist die App erreichbar unter  
   `https://DEIN-GITHUB-NAME.github.io/nordlingua/`

**Aufs Handy:** Adresse in **Chrome** öffnen → Menü ⋮ → **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“**. Beim ersten Tippen auf das Mikrofon „Zulassen“ wählen.

## Schritt 3 – APK herunterladen und installieren

Der Android-Bau braucht ca. 5–10 Minuten (läuft parallel zu Schritt 2).

1. Projektseite → rechts **Releases** → **„NordLingua APK (neueste Version)“** → **`NordLingua.apk`** antippen.
2. Datei öffnen → Android fragt einmalig nach **„Apps aus dieser Quelle installieren“** → erlauben.
3. Falls **Play Protect** warnt („unbekannter Entwickler“): **„Trotzdem installieren“**. Die App ist mit einem Debug-Schlüssel signiert – für den privaten Gebrauch ist das in Ordnung.
4. Beim ersten Mikrofon-Einsatz: **Zulassen**.

## Updates

Neue `index.html` im Projekt hochladen (**Add file → Upload files**, gleiche Datei überschreiben) → GitHub baut Web-App und APK automatisch neu. Die APK über dieselbe Release-Seite neu laden und drüberinstallieren – dein Lernstand bleibt erhalten.

## Wichtig zu wissen

- **Lernstand liegt lokal auf dem Gerät.** Web-App und APK haben getrennte Speicher. Zum Umziehen: in der App **Studio → Backup & Deck-Austausch (JSON)** exportieren und in der anderen App importieren.
- Übersetzen, Nachladen von Wörtern, Unterhaltungen laden und Spracherkennung brauchen Internet. Lernen, Blitz und Karten gehen auch offline.
- Die Android-App enthält die Web-Oberfläche plus Mikrofon-Berechtigung und das Spracherkennungs-Plugin.

## Wenn ein Bau rot wird

**Actions** → den roten Lauf antippen → den rot markierten Schritt öffnen → die letzten Zeilen kopieren und an Claude schicken. Häufige Ursachen:
- **Web-App rot:** Settings → Pages → Source steht noch nicht auf „GitHub Actions“.
- **APK rot beim Schritt „Android-Projekt erzeugen“ oder „APK bauen“:** Versionsproblem bei einem Paket – Fehlertext schicken, ich passe die Datei an.
- Der Schritt „App-Icon erzeugen“ und das Spracherkennungs-Plugin sind „weich“ eingebaut: schlagen sie fehl, wird die APK trotzdem gebaut (dann mit Standard-Icon bzw. ohne native Spracherkennung).
