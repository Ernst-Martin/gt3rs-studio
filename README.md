# 911 GT3 RS – Studio

Inoffizielle Fan-Website zum Porsche 911 GT3 RS (Generation 992) mit interaktivem 3D-Studio.

## Features

- 3D-Studio (Three.js r169): Drehen, Zoomen, 7 Lackierungen, 4 Kameraperspektiven, DRS-Heckflügel, Fahrmodus
- Detailliertes 3D-Modell des GT3 RS (`models/gt3rs.glb`, 4,2 MB) mit Lackwechsel, drehenden Rädern und DRS-Flügel
- Eigene 3D-Modelle laden: `.glb`, `.gltf` (eingebettet), `.fbx`, `.obj`, `.usdz` (nur ASCII/USDA)
- Abschnitte: Motor, Aerodynamik, Nordschleifen-Rundenzeit, Generationen, technische Daten
- Performance: Rendering pausiert außerhalb des Sichtbereichs, reduzierte Auflösung auf Mobilgeräten, `prefers-reduced-motion` wird respektiert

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
