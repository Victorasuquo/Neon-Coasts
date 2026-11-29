# Neon Coast

An open-world beach-city sandbox that runs entirely in the browser: drive, fly and sail across a coastal city, two islands and a mainland town, play a seven-chapter story, take side jobs and stay ahead of the police.

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Vercel

Import this repository in Vercel. Keep the framework preset on **Other**, with no build command and the output directory set to the repository root. Every push to the default branch redeploys.

## Phone and install

- **Phone mode:** open **Settings** (title screen or pause menu) and choose **Phone mode**, or leave it on **Auto** to switch on for touch screens. You get a move stick on the left, a look stick on the right, and buttons that change with what you're doing: on foot, driving, flying or on a boat.
- **Install as an app:** on Android and desktop Chrome or Edge, an **Install** banner appears (also under Settings). On iPhone, use Safari's Share button, then **Add to Home Screen**. The installed app opens full screen in landscape and works offline.
- **Updates:** bump `VERSION` in `sw.js` with each release; players see an **Update ready** banner.

## Tech

- Three.js r128 (WebGL), loaded from cdnjs
- Plain JavaScript in a single `index.html`; the world, characters, vehicles and textures are generated in code
- Web Audio API for engines, street ambience, sirens and the in-car radio
- Saves progress to `localStorage`
- Installable PWA: `manifest.webmanifest`, `sw.js` (offline cache) and `icons/`

## Controls

| Key | Action |
|---|---|
| WASD | Walk / drive / fly |
| Mouse | Look and aim (click the game to capture the mouse) |
| Click / F | Attack / shoot |
| E | Enter or leave a car, aircraft or boat |
| Space / Shift | Handbrake, or climb / dive when flying |
| Q, 1-3 | Switch weapon |
| R | Radio |
| H | Horn |
| C | Camera |
| M | City map |
| P / Esc | Pause |
