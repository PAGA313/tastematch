# TasteMatch 🎵

Musik-Discovery-App mit Tinder-Mechanik und echter Spotify-Integration.

---

## Schritt-für-Schritt Setup (ca. 10 Minuten)

### 1. Spotify Developer App erstellen

1. Gehe zu **https://developer.spotify.com/dashboard**
2. Logge dich mit deinem Spotify-Account ein
3. Klicke **"Create app"**
4. Fülle aus:
   - **App name:** TasteMatch
   - **App description:** Musik-Discovery
   - **Redirect URI:** `https://DEIN-USERNAME.github.io/tastematch/`
     → Ersetze `DEIN-USERNAME` mit deinem GitHub-Benutzernamen!
   - **APIs used:** Web API
5. Akzeptiere die Terms und klicke **Save**
6. Gehe zu **Settings** → kopiere die **Client ID**

---

### 2. Client ID in die App eintragen

Öffne `index.html` in einem Texteditor (z.B. Notepad, VS Code).

Suche diese Zeile (ca. Zeile 3):

```javascript
const CLIENT_ID = 'YOUR_SPOTIFY_CLIENT_ID';
```

Ersetze `YOUR_SPOTIFY_CLIENT_ID` mit deiner echten Client ID, z.B.:

```javascript
const CLIENT_ID = '1a2b3c4d5e6f7g8h9i0j';
```

Speichern.

---

### 3. Auf GitHub hochladen

1. Gehe zu **https://github.com** → einloggen (oder kostenlosen Account erstellen)
2. Klicke oben rechts auf **"+"** → **"New repository"**
3. Name: `tastematch` (exakt so, kleingeschrieben)
4. Sichtbarkeit: **Public** (wichtig für kostenlose GitHub Pages!)
5. Klicke **"Create repository"**
6. Klicke auf **"uploading an existing file"**
7. Ziehe alle 4 Dateien rein: `index.html`, `manifest.json`, `icon.svg`, `README.md`
8. Klicke **"Commit changes"**

---

### 4. GitHub Pages aktivieren

1. Im Repository → Reiter **"Settings"**
2. Links im Menü: **"Pages"**
3. Unter **Source** → wähle **"Deploy from a branch"**
4. Branch: **main**, Folder: **/ (root)**
5. Klicke **Save**
6. Nach 1–2 Minuten erscheint: `https://DEIN-USERNAME.github.io/tastematch/`

---

### 5. Redirect URI prüfen

Die URL in Schritt 1 muss **exakt** mit deiner GitHub Pages URL übereinstimmen — inkl. dem `/` am Ende!

Beispiel: `https://maxmustermann.github.io/tastematch/`

---

## App auf Handy installieren

**iPhone (Safari):**
1. Öffne `https://DEIN-USERNAME.github.io/tastematch/` in Safari
2. Tippe auf das Teilen-Symbol (↑)
3. "Zum Home-Bildschirm" → "Hinzufügen"

**Android (Chrome):**
1. Öffne die URL in Chrome
2. Tippe auf die drei Punkte (⋮) → "Zum Startbildschirm hinzufügen"

---

## Features

- ✅ Echter Spotify OAuth 2.0 Login (PKCE, kein Server nötig)
- ✅ Spotify Recommendations API (echte personalisierte Vorschläge)
- ✅ Audio Features API (Energie, Tempo, Tanzbarkeit, Stimmung analysiert)
- ✅ 30-Sekunden Vorschau direkt im Browser
- ✅ Like ♥ / Nope ✕ / Favorit ★ mit Swipe oder Buttons
- ✅ Algorithmus lernt mit jedem Swipe
- ✅ Liked Songs als Spotify-Playlist speichern
- ✅ Installierbar als PWA (kein App Store nötig)
- ✅ Touch-Swipe auf Handy, Pfeiltasten auf Desktop

---

## Hinweise

- Spotify erlaubt bei neuen Apps nur **25 zugelassene Nutzer** (Quota Mode). 
  Für mehr Nutzer → Spotify Extension Request stellen (kostenlos).
- Audio-Vorschauen (30 Sek.) sind von Spotify bereitgestellt; nicht alle Tracks haben eine.
- Alle Daten bleiben im Browser — kein eigener Server, keine Datenbank.
