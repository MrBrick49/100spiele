# 100 Spiele

Eine Sammlung kleiner Browser-Spiele als statische HTML-Projekte. Die zentrale `index.html` dient als Spiele-Uebersicht mit Suche, Sortierung und Links zu den einzelnen Spielen.

## Inhalt

- `index.html` - zentrale Spiele-Uebersicht
- `image.png` - Bild/Asset fuer die Uebersicht
- `2048fusion/` - 2048 Fusion
- `emojimemoryrace/` - Emoji Memory Race
- `escapethemaze/` - Escape the Maze
- `farbenjagd/` - Farbenjagd
- `flappyblock/` - Flappy Block
- `minimemory/` - Mini Memory
- `numbertapgame/` - Number Tap Game / Flexi Game
- `pixelpainterbattle/` - Pixel Painter Battle
- `quizgame/` - Quiz Game
- `rapidmath/` - Rapid Math
- `simonremix/` - Simon Remix
- `snakegame/` - Snake Game
- `spacedodger/` - Space Dodger
- `tapreflex/` - Tap Reflex

## Starten

Da die Spiele aus statischen HTML-Dateien bestehen, kann die Sammlung direkt im Browser geoeffnet werden:

```text
index.html
```

Alternativ kann ein lokaler Webserver im Projektordner gestartet werden, zum Beispiel:

```powershell
python -m http.server 8000
```

Danach ist die Uebersicht unter `http://localhost:8000` erreichbar.

## Struktur eines Spiels

Jedes Spiel liegt in einem eigenen Ordner und besitzt eine eigene `index.html`. Dadurch koennen Spiele einzeln geoeffnet, bearbeitet oder auf einen Webserver kopiert werden.

## Deployment

Fuer die Veroeffentlichung reicht es, den kompletten Ordnerinhalt auf einen statischen Webhost zu laden. Die Unterordner muessen ihre Namen behalten, damit die Links aus der Spiele-Uebersicht korrekt funktionieren.
"# 100spiele" 
