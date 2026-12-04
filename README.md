# Field Scout

Obstacle scouting app for the Pyka mapping process (Step 4: full safety-critical feature scout).
Mark power poles, power lines, guy wires and tall features with the phone GPS and export a KML/KMZ for the mapping team.

App de scouting de obstáculos para o processo de mapeamento da Pyka (Step 4). Interface em inglês, com botão para português.

## Features
- Obstacle types: power pole, tower, irrigation pivot, building, other
- 3 ways to mark, picked at the bottom of the map: **Point** (GPS averaging up to 30 samples, accuracy-weighted; the pin drops on its own at ±1.5 m, or save it as it is; on the averaging screen you can also place it on the satellite image), **Line** (mark the poles of a power line or guy wire in order), **Offset** (bearing + distance with compass and rangefinder)
- **Line mode**: poles saved in sequence become a Power Line (or Guy Wire) LineString
- Height AGL, width, notes, photos per obstacle
- **Scout track** recording (keeps running with the screen off in the iOS app)
- Import farm KML/KMZ → spray areas + **1.5 km buffer**; each obstacle is tagged `spray_area` / `within_1_5km` / `beyond_1_5km`
- Export **KMZ** (with photos), **KML**, **CSV** — always in English
- **How to use**: a 6-step tour on first launch (Menu → How to use) with a 1-minute demo video (`www/media/tutorial.mp4`)
- **Appearance**: Automatic (follows the device), Light or Dark, in the menu
- **3D view**: satellite on terrain with every obstacle extruded to its height and wires between pole tops
- Works offline; map tiles you view are cached on the device
- Edit, move, delete, undo

## Web version
Published automatically to GitHub Pages from `www/`. Open on the phone → Share → Add to Home Screen.
On a computer (wide screen + mouse) the same address opens a desktop layout: side panel, click the map to place an obstacle, keys 1–5 pick a type, Esc closes, Ctrl+Z undoes.

## iOS app (SideStore)
Every push to `main` runs `.github/workflows/ios.yml` on a macOS runner and publishes an **unsigned** `FieldScout.ipa`
to the `latest` release. On the iPhone: download the IPA → open SideStore → **+** → pick the file. SideStore signs it with your Apple ID.

## Dev
```
npm ci
npm run serve        # http://localhost:8080
npx cap sync ios     # after changing www/
```
