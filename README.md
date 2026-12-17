# Gold- und Silberschmiede Wien – Pageflow-Elemente

| Datei | Inhalt | Höhe in Pageflow |
|---|---|---|
| karte.html | Karte aller Gold- und Silberschmiede, Hover-Infos, Video-Klick (Museum, Jarosinski & Vaugoin) | 600 px |
| zeitstrahl-geschichte.html | Zeitstrahl Geschichte des Gold- und Silberschmiedens | 620 px |
| zeitstrahl-jarosinski-vaugoin.html | Zeitstrahl Jarosinski & Vaugoin | 620 px |
| ich-liebe-nadine.html | Schlagendes Herz „ICH LIEBE NADINE“ mit aufsteigenden Herzen und zwei küssenden Affen. 1. Tippen: die Affen werfen wild mit Herzen. 2. Tippen: sie gehen Hand in Hand ins Bett („Bitte nicht stören“, das Bett quietscht; der Ton wird im Browser erzeugt). Im Bett startet „Lovefool“ von The Cardigans im Spotify-Player unten links (ohne Spotify-Login nur 30 Sekunden Vorschau). Jedes weitere Tippen: ein Affenbaby mit Windel läuft herum | 600 px |
| index.html | Übersicht mit allen Einbettungs-URLs zum Kopieren | – |

## Online stellen (GitHub Pages)

1. Alle Dateien dieses Ordners ins Repo hochladen (auf GitHub: „Add file“ → „Upload files“, alles hineinziehen, „Commit changes“).
2. Im Repo: **Settings → Pages → Branch: main, Ordner: / (root) → Save**.
3. Nach 1–2 Minuten erscheint dort die Adresse, z. B. `https://BENUTZERNAME.github.io/REPONAME/`.
   Diese Seite (index.html) zeigt die fertigen URLs aller Elemente.

Hinweis: GitHub Pages ist bei kostenlosen Konten nur für **öffentliche** Repos verfügbar.

## In Pageflow einbinden

**+ → Iframe Embed** → URL einfügen, z. B. `https://BENUTZERNAME.github.io/REPONAME/karte.html` → Höhe laut Tabelle.

## Inhalte bearbeiten

Datei auf GitHub öffnen → Stift-Symbol (Bearbeiten). Oben im Skript steht der Abschnitt **DATEN ZUM BEARBEITEN**.

- **Karte:** pro Ort `adresse`, `lat`, `lng`, `typ` (`gold` / `silber` / `beide`), `betriebe` (Name, Zusatz).
  Video: bei `video` einen YouTube-, Vimeo- oder `.mp4`-Link eintragen.
- **Zeitstrahlen:** pro Eintrag `jahr`, `titel`, `text`, `bild` (Bild-URL; `""` = grauer Platzhalter, `null` = kein Bild).
  `popup` macht den Eintrag anklickbar: `text`, `video`, `bild`. `quelle` steht klein im Popup.
  Beide Zeitstrahlen haben einen leicht durchsichtigen Hintergrund (`--hintergrund` oben im CSS, letzte Zahl = Deckkraft).
  Zeitstrahl Geschichte: Im Popup erscheint das Bild des Eintrags größer (`popup.bild` ersetzt es, ein Video hat Vorrang).
  Zeitstrahl Jarosinski & Vaugoin: Das Popup zeigt nur ein Video (`popup.video`); bis es da ist, `videoPlatzhalter: true`.
- Bilder können mit ins Repo hochgeladen werden (z. B. Ordner `bilder/`), dann als `bilder/name.jpg` eintragen.
- Videos liegen im Ordner `videos/` als MP4 (H.264), z. B. `videos/name.mp4`. Dateien über 100 MB nimmt GitHub nicht an.

Änderungen sind nach dem Speichern in ca. 1 Minute online, Pageflow zeigt sie automatisch.

## Quellen

- Betriebe: WKO Firmen A–Z, Stand Dezember 2026. Geokodierung: OpenStreetMap/Nominatim.
- Grundkarte: OpenFreeMap (Stil „Positron“, vereinfacht), © OpenMapTiles, Daten © OpenStreetMap-Mitwirkende (ODbL). Falls OpenFreeMap nicht erreichbar ist: basemap.at (Graustufen), CC BY 4.0.
- Geschichte: Wien Geschichte Wiki, Stichwort „Goldschmiede“.

## Datenschutz

Geladen werden: Kartendaten von OpenFreeMap (bei Ausfall Kartenkacheln von basemap.at, Server der Stadt Wien), Leaflet und MapLibre von cdnjs, die MapLibre-Erweiterung für Leaflet von jsDelivr, Videos von YouTube (youtube-nocookie) bzw. Vimeo. Auf „Ich liebe Nadine“ wird der Spotify-Player erst nach dem zweiten Tippen geladen.
