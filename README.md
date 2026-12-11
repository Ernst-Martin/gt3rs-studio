# 911 GT3 RS – Studio

Inoffizielle Fan-Website zum Porsche 911 GT3 RS (Generation 992) mit interaktivem 3D-Studio.

## Features

- **Hero:** zentriertes 3D-Modell (Three.js r169) mit Hotspots, 7 Lackierungen, 4 Perspektiven, DRS-Heckflügel, Fahrmodus
- **Aerodynamik:** zweite 3D-Szene mit animierter Luftströmung, Tempo-Regler (0–285 km/h) und Abtriebspfeilen
- **Motor:** bedienbarer Drehzahlmesser („Gas geben“ halten), Schaltlichter, Begrenzer, Schaltdemo, optionaler Motorsound (WebAudio), Leistungs-/Drehmomentkurve
- **Nordschleife:** Duell GT3 RS gegen GT3 mit Zeitraffer (Echtzeit bis 60×), Rückstand, Kilometer und Kurvennamen
- Eigene 3D-Modelle laden: `.glb`, `.gltf` (eingebettet), `.fbx`, `.obj`, `.usdz` (nur ASCII/USDA)
- Performance: jede 3D-Szene rendert nur, wenn sie sichtbar ist; reduzierte Auflösung auf Mobilgeräten; `prefers-reduced-motion` wird respektiert

## Lokal starten

```bash
python -m http.server 8000
```

Dann `http://localhost:8000` öffnen.

## GitHub Pages

Settings → Pages → Source: „Deploy from a branch“ → Branch `main`, Ordner `/ (root)`.

## Sicherheit

- Keine Secrets, API-Keys oder Credentials im Code
- Externe Bibliotheken: Three.js 0.169.0 (gepinnt) über cdn.jsdelivr.net, Schriften über Google Fonts – alles per HTTPS
- Vor produktivem Einsatz Review durch eine zweite Person (Vier-Augen-Prinzip)

## Hinweis

Keine Verbindung zur Porsche AG. „Porsche“, „911“ und „GT3 RS“ sind Marken ihrer jeweiligen Inhaber.

## 3D-Modell – Lizenz

„[Porsche GT3 RS](https://sketchfab.com/3d-models/porsche-gt3-rs-e738eae819c34d19a31dd066c45e0f3d)“ von [Black Snow](https://sketchfab.com/BlackSnow02), lizenziert unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Änderungen: Für das Web optimiert mit glTF-Transform (dedup, prune, WebP-Texturen, Meshopt-Kompression), 19,3 MB → 4,2 MB.

Fällt das Laden aus, zeigt die Seite automatisch ein stilisiertes Ersatzmodell.
