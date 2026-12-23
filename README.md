# Landmarks

Point your phone at a skyline, a mountain or an island and it names what you see, with height, distance and the year it opened.

**[Open the app](https://burnware-three.vercel.app/landmarks/)** on your phone. It also works on a computer, where you drag to look around.

<p>
  <img src="docs/city.jpg" width="31%" alt="Lower Manhattan through the camera, with names and heights over the towers: 3 World Trade Center, 320 m high">
  <img src="docs/mountains.png" width="31%" alt="The mountains north of Innsbruck as a drawing: Hafelekarspitze, 5 km away, and two peaks behind it with dashed labels">
  <img src="docs/night.png" width="31%" alt="Lower Manhattan as a drawing at night, with lit windows: One World Trade Center, 541 m high">
</p>

The mountains and buildings in these pictures are real. The camera picture in the first one is made up.

## What it does

- **Names mountains, islands, towns and buildings**, up to about 200 km away.
- **Knows what's really in view.** A mountain behind another mountain only gets a dashed label. The same goes for buildings behind buildings.
- **Lines itself up.** The compass in a phone is often 10 to 20 degrees off. The edge of the sky is known exactly, so the names move until that line fits the camera picture. If that doesn't work, drag them onto the real thing with one finger.
- **Finds your exact spot in a street.** There the location is some metres off, and that's enough to put a name on the wrong house. Turn around once, slowly, and the roofs tell where you stand.
- **Looks from anywhere.** For places where you aren't, the view is drawn from the real hills and buildings. Look from a famous viewpoint, over the roofs of any place you search, or from the top of whatever you see.
- **Tells you more.** Tap a building for its floors, its year, a short text from Wikipedia, and the shops and offices inside.
- **Takes pictures** with the names in them.
- **Works without internet** in every place you've looked at before.

There is no account, no tracking and no API key.

## Put it on your phone

1. Open https://burnware-three.vercel.app/landmarks/ in Safari on an iPhone, or in Chrome on an Android phone.
2. On an iPhone, tap **Share**, then **Add to Home Screen**. In Chrome, tap the **⋮** menu, then **Add to Home screen**.
3. Open it from the home screen, tap **Open the camera**, and allow motion, location and the camera.

If your phone doesn't give the location, the app shows you how to turn it on. You can also type where you are and still use the camera.

On a tower or a high floor, tell it how high up you are: tap the gear, then **+**. From up there you see much more.

It's made for the iPhone. Android phones with a compass should work too, but that hasn't been tried yet.

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or newer. There is nothing to install.

```
git clone https://github.com/franzxsu/landmark-finder.git
cd landmark-finder
node tests/serve.mjs
```

Then open http://localhost:8794/ in your browser. This version has a small made-up world and needs no internet: tap **Look from another place** and type Testville. For the real world, start it with `node tests/serve.mjs real`.

## Put your own copy online

The app is plain files plus one small function, `api/land.mjs`, written for [Vercel](https://vercel.com). Import the repo there, leave every setting as it is, and deploy. It needs no keys and no environment variables.

Any other host with https will do as well, for example GitHub Pages. Without the function, the phone asks the public map servers itself. That works too, but it takes longer and loads much more.

## How it works

**The land** (`js/ground.js`). 1,440 lines go out from where you stand, over heights that get coarser with distance. The Earth curves away and the air bends light a little, and both are part of the sum.

**What hides what** (`js/see.js`). The view is cut into 3,600 slices of 0.1 degrees. Every building goes in from near to far, and out comes one ranked list of everything with a name.

**Lining up** (`js/match.js`, `js/eye.js`). It looks for the edge of the sky in the camera picture and moves the names until the known edge fits. In 320 tries with made-up pictures (real terrain, clouds, haze, noise, a compass that was up to 25 degrees off) it found the right direction 146 times, usually within 0.5 degrees and after 2 to 3 seconds. It said nothing 167 times and was wrong 7 times, 5 of them in one spot where the picture didn't match the map. With real cameras it hasn't been measured yet.

**The exact spot in a street** (`js/street.js`). The pictures you take while turning are put together to one round picture. Hundreds of spots and directions around your location are tried, and the best one is where the roofs on the map meet the sky just like in the picture. What the sky looks like is learned from the pictures themselves. Many heights on the map are only guesses, so every house may turn out higher or lower. In 40 made-up streets with wires, trees and clouds, a location about 9 m off, a compass up to 28 degrees off and 6 of 10 heights only guessed, it was sure after one turn in 116 of 120 tries, and right in 115 of them: usually within 1 m and 1 degree. Before the turn 25 % of the names sat on the right house, afterwards 85 %. At night it was sure in 80 of 96 tries and right in 78. A real street is still to come.

**Data** (`js/files.js`, `js/boil.js`, `js/load.js`, `api/land.mjs`). The public files are big: pictures full of heights, map pieces, a file with the world's buildings. The function on the server boils them down to the little that's needed. It's made of the same code the phone has, so the phone can also do it alone.

**Offline** (`sw.js`). The whole app is kept on the phone, and so is every place you've looked at. An update is downloaded and checked completely before it replaces the old copy.

## Privacy

The camera picture never leaves the phone. Your place is rounded to about 10 km before it's used to look up names. For buildings, the servers see which 2 km square you're in.

## Working on it

No framework, no libraries and no build step. What you see in the repo is what runs.

```
node --test tests/*.test.mjs     # the tests
node tools/build-api.mjs         # after a change to geo.js, files.js, boil.js or tools/api.js
node tools/build-files.mjs       # after every change to the app, so that phones notice the update
```

| Folder | What's in it |
| --- | --- |
| `js/`, `css/`, `index.html` | the app |
| `api/` | the function that looks things up, made by `tools/build-api.mjs` |
| `data/` | how far a compass is off in every part of the world, from the World Magnetic Model 2025 |
| `tests/` | the tests, and a server with a made-up world |
| `tools/` | the scripts that make `api/` and `files.json`, and the icon |

The icon is `tools/icon.html`, photographed at 180, 192 and 512 pixels.

## Thanks

- **Heights:** [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) on AWS, from [many public sources](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)
- **Mountains, islands, towns, lakes:** [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://openmaptiles.org), data from [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL)
- **Buildings and what's inside them:** [Overture Maps Foundation](https://overturemaps.org), with data from OpenStreetMap (ODbL), Microsoft, Google, Esri and others
- **Facts:** [Wikipedia](https://en.wikipedia.org) (CC BY-SA 4.0) and [Wikidata](https://www.wikidata.org) (CC0)
- **Finding places by name:** [Photon](https://photon.komoot.io), data from OpenStreetMap
- **Typeface:** [Red Hat Display](https://github.com/RedHatOfficial/RedHatFont), SIL Open Font License ([full text](fonts/OFL.txt))
