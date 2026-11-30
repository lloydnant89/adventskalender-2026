# Adventskalender 2026 — Videofassung

Dieses separate Projekt enthält den Adventskalender mit Videos für den
1. bis 24. Dezember 2026. Die Audiofassung von 2025 bleibt im eigenen
Repository unter `https://lloydnant89.github.io/adventskalender-2025/`.

## Videos

Lege Videos in `video/` ab. Unterstützt werden `mp4`, `webm` und `ogv`:

- `01_Der_erste_Schnee.mp4`
- `02_Das_Gloeckchen_im_Schnee.mp4` (Umlaute wie `ö` oder `oe` sind möglich)
- alternativ `Kapitel1.mp4` bis `Kapitel24.mp4`

Die Kapitelnamen stehen in `chapters.json`. Noch nicht vorhandene Videos müssen
ergänzt werden.

**Wichtig:** `video/01_Der_erste_Schnee.mp4` ist größer als GitHubs Limit von
100 MB pro Datei. Videos können deshalb extern, zum Beispiel in einem
öffentlichen Cloudflare-R2-Bucket, liegen. In `config.json` muss `videoPath`
dann auf die öffentliche Basis-URL des Buckets zeigen und mit `/` enden.
Die Objekte müssen dieselben Dateinamen wie oben verwenden.
Der lokale Ordner `video/` ist in `.gitignore` ausgeschlossen und wird nicht
nach GitHub hochgeladen.

Für R2 muss außerdem eine CORS-Regel Browseranfragen von
`https://lloydnant89.github.io` mit den Methoden `GET` und `HEAD` erlauben.
Für lokale Tests muss zusätzlich `http://localhost:8000` erlaubt sein. Die
öffentliche `r2.dev`-URL ist laut Cloudflare für Entwicklungszwecke gedacht und
kann begrenzt sein; für den dauerhaften Produktivbetrieb wird eine eigene
Domain empfohlen.

## Konfiguration und Test

In `config.json` stehen Jahr, Monat (`monthIndex`: 11 für Dezember), Videopfad
und Hintergrundbild. `layout.json` enthält die Positionen der Türchen. Die
Freigabe richtet sich nach der lokalen Uhrzeit der Besucher.

Zum lokalen Test einen HTTP-Server im Projektordner starten, zum Beispiel
`python -m http.server 8000`, und `http://localhost:8000/` öffnen.

## Veröffentlichung auf GitHub Pages

1. Ein separates Repository `lloydnant89/adventskalender-2026` erstellen.
2. Die Projektdateien auf dessen Branch `main` hochladen und die Videos über
   `videoPath` extern bereitstellen.
3. Unter Settings → Pages den Branch `main` und den Ordner `/ (root)` auswählen.
4. Nach dem Deployment ist die Seite unter
   `https://lloydnant89.github.io/adventskalender-2026/` erreichbar.
