# MAYDAY ✈️

**Think like an engineer. Fly like a pilot.**

MAYDAY is a 3D flight game that runs in any web browser. You fly real defence and rescue missions in the real aircraft that flew them.
Before every mission, an aerospace engineer recommends the right aircraft and loadout and explains why. A short demo shows you what to do, and then you take the controls, in the cockpit or in chase view.

**▶ Play:** `https://<your-github-username>.github.io/mayday/` (see [Publish on GitHub Pages](#publish-on-github-pages))

![Mission board](docs/menu_1366.jpg)

## Features
- **12 missions based on real events**, each set at the real place with its own terrain, weather and time of day
- **21 real aircraft**: fighters, transports and helicopters, each with its own speed, agility, sensors and weapons
- **Aerospace engineer briefing:** the best aircraft and loadout for each mission, and the reasons
- **Automatic demo** before every mission
- **Working 3D cockpit:** head-up display, glass-cockpit screens and clickable switches
- **Helicopter flight:** hover, winch people up and land on mountain pads
- **Runway landings:** land, stop, load passengers and take off again
- **Weapon coach:** tells you step by step what to do next
- **Live score**, realistic sound and touch controls for phones and tablets
- **Aircraft modelled in Blender** (see [Blender models](#blender-models))

![Su-30MKI in the hangar](docs/bay_su30.jpg)

## Missions
| Mission | Real event | Engineer's pick |
|---|---|---|
| Weapons training | Practice range | F-16 |
| Golden Globe rescue | Abhilash Tomy, Southern Indian Ocean, 2018 | P-8I |
| Kerala floods | Kerala, India, 2018 | C-130J |
| September 11 (what if?) | New York, 2001 | F-15C |
| Balloon shootdown | Off South Carolina, 2023 | F-22 |
| Operation Safed Sagar | Tiger Hill, Kargil, 1999 | Mirage 2000 |
| Kedarnath floods | Uttarakhand, 2013 (helicopter winch rescue) | Mi-17 |
| Operation Ganga | Bucharest evacuation airlift, 2022 | C-17 |
| Operation Meghdoot | Siachen Glacier, 1984 (high-altitude landings) | Mi-17 |
| Entebbe rescue | Entebbe, Uganda, 1976 (night landing) | C-130J |
| Chennai floods | Chennai rooftop rescues, 2015 | Dhruv |
| Tangail airdrop | Tangail, East Bengal, 1971 (paradrop) | An-32 |

Places are real, but distances are shortened for play.

| | |
|---|---|
| ![Kedarnath](docs/fly_kedarnath.jpg) | ![Chennai](docs/fly_chennai.jpg) |
| ![Tangail demo](docs/demo_tangail.jpg) | ![Entebbe at night](docs/take_entebbe.jpg) |

## Aircraft
F-35A · F-16 · F-22 · F-15C · Mirage 2000 · Rafale · C-130J · P-8I · MiG-21 · A-10 · C-17 · Su-30MKI · Tejas · Mi-17 · Chinook · MiG-29 · Eurofighter Typhoon · Il-76 · An-32 · HAL Dhruv · AH-64 Apache

![Hangar](docs/hangar.jpg)

## Controls
| | Keyboard | Phone or tablet |
|---|---|---|
| Pitch / roll | W S / A D (or arrow keys) | Drag on the screen |
| Rudder | Q E | |
| Throttle (helicopters: up/down) | Shift / Ctrl | ▲ ▼ buttons |
| Fire, drop, winch (hold) | Space or Enter | FIRE |
| Change weapon | Tab or 1–4 | WPN |
| Flares | X | FLR |
| Landing gear · flaps · master arm | G · V · Y | |
| Cockpit / chase camera | C | CAM |
| Weapon coach | K | |
| Pause | P | ⏸ |

## Run it on your computer
- **Easiest:** double-click `index.html`.
- **For development:** open the folder in **VS Code**, install the **Live Server** extension (it's recommended automatically) and click **Go Live**.

There's no build step. It's plain HTML, CSS and JavaScript using [Three.js](https://threejs.org/) r128 from a CDN.

## Publish on GitHub Pages
1. Create a new repository on GitHub called `mayday`.
2. Upload everything in this folder, either by dragging the files onto **Add file → Upload files**, or with git:
   ```bash
   git init && git add . && git commit -m "MAYDAY"
   git branch -M main
   git remote add origin https://github.com/<your-github-username>/mayday.git
   git push -u origin main
   ```
3. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**. The included workflow (`.github/workflows/pages.yml`) publishes the game.
   You can also choose **Deploy from a branch → main → / (root)**.
4. After a minute the game is live at `https://<your-github-username>.github.io/mayday/`.

## Blender models
The 13 newer aircraft (MiG-21, A-10, C-17, Su-30MKI, Tejas, Mi-17, Chinook, MiG-29, Typhoon, Il-76, An-32, Dhruv, Apache) were built in **Blender** from real-world dimensions:

- `blender/specs.py`: the measurements of each aircraft (length, wingspan, sweep, tails, engines, rotors)
- `blender/blender_build.py`: builds the models in Blender and exports `.fbx`/`.obj` (`--render` also makes preview images)
- `blender/blender_glb.py`: exports the `.glb` files in `models/` that the game loads

To rebuild them you need Blender's Python module: `pip install bpy`, then `python blender/blender_glb.py`.
`js/models.js` holds the same models packed as text, so the game also works when you open `index.html` straight from disk.
If you change a model, regenerate that file too (it is a simple base64 map of `models/*.glb`).

## Project layout
```
index.html            the page
css/style.css         the look
js/game.js            the game (flight models, missions, cockpit, HUD, sound)
js/models.js          Blender models packed for offline play
models/*.glb          Blender models
blender/              scripts that build the models in Blender
docs/                 screenshots
.github/workflows/    GitHub Pages deployment
```

## Credits
Made for the HUKU AI+ Bootcamp final presentation. Built with Three.js and Blender.
Aircraft data and mission histories are simplified for play. Real figures are approximate.
