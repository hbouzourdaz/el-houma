# El Houma · الحومة

A free driving and city-life game set in Sétif, Algeria, by **Hakim Bouzourdaz حكيم بوزورداز**. It runs in the browser, and as a package for Windows, macOS, Linux and Android that never needs the internet.

لعبة قيادة وحياة يومية في مدينة سطيف الجزائرية. تعمل في المتصفح، وكحزمة لويندوز وماك ولينكس وأندرويد لا تحتاج الإنترنت.

![Circuit race](docs/play/ui/g_track.webp)

## Play

In the browser: <https://hbouzourdaz.github.io/el-houma/>. Packages for Windows, macOS, Linux and Android are on the site and on the branch [`downloads`](https://github.com/hbouzourdaz/el-houma/tree/downloads).

- **Windows** 7 or later. WebGL 2 is needed, so an old graphics driver may have to be updated.
- **macOS** packages are signed ad hoc, not by Apple. The first time, allow the app under System Settings, Privacy & Security.
- **Linux**: unpack and run `el-houma`.
- **Android** 7 or later.

From version 1.3.0 the packages update themselves: with a connection they fetch only the files that changed from the site, check each against its SHA-256, and use them at the next start. Settings, Updates turns it off.

## Controls

`W A S D` drive and walk · `F` get in, get out, use · `I` engine · `B` seat belt · `J` windows · `Z` `C` indicators · `H` horn · `V` camera · `L` lights · `K` wipers · `R` radio · `M` map · `G` garage · `Esc` menu. On a phone: the wheel on the screen, or tilt the phone (Settings, Steering).

## Licences

Models, textures, sounds, fonts and libraries belong to their authors and are used under CC0, CC BY, MIT, OFL, Zlib and Apache 2.0. Every one is listed with its author, source and changes in [`docs/play/licenses.json`](docs/play/licenses.json). Map data © OpenStreetMap contributors (ODbL) and Overture Maps Foundation. Car and brand names belong to their owners, who have no part in this game.

The game's own code is © Hakim Bouzourdaz, all rights reserved. Its source is not published.
