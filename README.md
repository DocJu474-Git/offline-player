# Offline Player

Ein MP3-Player, der komplett ohne Internet läuft. Importierte Musik und Playlists
werden im Browser-Speicher (IndexedDB) abgelegt und bleiben erhalten.

## Starten

**Am einfachsten (Windows):** `start.cmd` doppelklicken. Es öffnet sich
http://localhost:8765/ im Browser. Das Fenster mit dem Server muss offen bleiben,
solange der Player läuft.

**Ohne Server:** `index.html` direkt doppelklicken. Funktioniert ebenfalls offline,
nur die Installation als App (siehe unten) ist dann nicht möglich.

## Als App installieren

1. Player über `start.cmd` öffnen (Chrome oder Edge).
2. In der Adressleiste auf das Symbol „App installieren“ klicken
   (oder Menü ⋯ → „Apps“ → „Offline Player installieren“).
3. Danach startet der Player wie ein normales Programm aus dem Startmenü.
   Beim ersten Start muss der Server (`start.cmd`) laufen, danach wird die App
   auch ohne Server aus dem Cache geladen.

Auf dem Handy: Ordner auf einen Webspace oder ins Heimnetz legen, Seite im Browser
öffnen und „Zum Startbildschirm hinzufügen“ wählen.

## Bedienung

- **Importieren:** Button „Importieren“ → Audiodateien, ganzer Ordner oder alle Dateitypen.
  Am PC auch Dateien oder Ordner ins Fenster ziehen.
  MP3, M4A, AAC, OGG, OPUS, WAV, FLAC. Titel/Interpret werden aus ID3-Tags gelesen.
  Oben rechts steht, wie viel Speicher belegt und noch frei ist.
- **Listen:** Tab „Listen“ → „+ Neue Liste“ → „Titel hinzufügen“.
  Über ⋯ an einem Titel: abspielen, verschieben, entfernen, in andere Liste kopieren.
- **Player-Tasten:** Vorheriger Titel · −20 s · −10 s · Play/Pause · +10 s · +20 s · Nächster Titel.
  Darunter Zufall, Wiederholen (alle / ein Titel), Geschwindigkeit, Stumm-Taste und Lautstärke.
- **Geschwindigkeit:** − und + ändern das Tempo in 5-%-Schritten von 0,50× bis 2,00×.
  Gedrückt halten läuft schnell durch. Antippen der Zahl setzt auf 1,00× zurück.
- **Mehrere Titel entfernen:** Auf der Titel-Seite „Auswählen“ tippen, Titel antippen
  (oder „Alle“), dann „Entfernen“. Am PC markiert Umschalt+Klick einen ganzen Bereich.
- **Hell / Dunkel:** Sonne-/Mond-Symbol oben rechts. Ohne Auswahl folgt die App dem System.
- Der Player merkt sich Titel und Position beim Schließen.

## Tastatur

| Taste | Aktion |
|---|---|
| Leertaste | Play / Pause |
| ← / → | 10 s zurück / vor |
| Umschalt + ← / → | 20 s zurück / vor |
| Strg + ← / → | vorheriger / nächster Titel |
| M | Stumm an / aus |
| − / + | 5 % langsamer / schneller |
| Esc | Auswahlmodus beenden |

Die Sperrbildschirm- und Headset-Tasten (Play, Pause, nächster Titel, ±10 s)
werden über die Media Session API unterstützt.

## Dateien

- `index.html` – die komplette App
- `manifest.json`, `sw.js`, `icon*.png`, `icon.svg` – für die Installation als App
- `start.cmd` / `start.sh` – lokaler Mini-Server (Python)
