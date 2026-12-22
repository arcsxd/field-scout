# Field Scout

Obstacle scouting app for the Pyka mapping process (Step 4: full safety-critical feature scout).
Mark power poles, power lines, guy wires and tall features with the phone GPS and export a KML/KMZ for the mapping team.

App de scouting de obstáculos para o processo de mapeamento da Pyka (Step 4). Interface em inglês, com botão para português.

## Features
- Obstacle types: power pole, tower, irrigation pivot, building, other
- 3 ways to mark: **GPS averaging** (5–30 s, accuracy-weighted), **pick on satellite map**, **bearing + distance** (compass + rangefinder)
- **Line mode**: poles saved in sequence become a Power Line (or Guy Wire) LineString
- Height AGL, width, notes, photos per obstacle
- **Scout track** recording (keeps running with the screen off in the iOS app)
- Import farm KML/KMZ → spray areas + **1.5 km buffer**; each obstacle is tagged `spray_area` / `within_1_5km` / `beyond_1_5km`
- **Mapping areas (Pelican 2)** (Menu → Mapping areas): covers the spray areas plus a **1 km turning strip**, picks the pass direction that needs the fewest passes/turns, and splits the region into areas of at most **3000 ha** cut along the passes (no pass is split). Size, strip, pass spacing and direction can be changed. Exported as its own KML and inside the main KML/KMZ
- **Map by tracking** (Menu → Map by tracking): walk or drive along a boundary and the app records it like the track, but a vertex is kept **only when the GPS reports an accuracy within the limit (default ±2 m)**; imprecise fixes and impossible jumps are discarded and the line waits for precision to return. Saves closed areas (ha) or open lines, shows points/worst/average accuracy/longest gap, can be added to the farm boundaries (then used for zones and mapping areas), exported in the KML/KMZ, and each item can also be exported **on its own as a KML** (KML button in the list, *Export KML* in the map popup). Undo removes the last point while mapping. Native app keeps recording with the screen off. **Edit** (list or map popup): drag a vertex to move it, tap it to delete it, drag a light midpoint to insert one, simplify (removes points within a chosen deviation, keeps the original GPS vertices), rename by tapping the name, undo step by step; moved/inserted vertices are flagged as edited (no GPS accuracy). Saving also updates the farm boundary if the area was added to the farm. While a point is being dragged, a **magnifier** above the finger shows the spot under it (3 zoom levels deeper, crosshair, distance moved); in the editor the map can zoom past the imagery limit (to 22) and crowded handles are thinned out until you zoom in.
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
