# Neon Coast

An open-world beach-city sandbox that runs entirely in the browser: drive, fly and sail across a coastal city, two islands and a mainland town, play a seven-chapter story, take side jobs and stay ahead of the police.

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Vercel

Import this repository in Vercel. Keep the framework preset on **Other**, with no build command and the output directory set to the repository root. Every push to the default branch redeploys.

## Tech

- Three.js r128 (WebGL), loaded from cdnjs
- Plain JavaScript in a single `index.html`; the world, characters, vehicles and textures are generated in code
- Web Audio API for engines, street ambience, sirens and the in-car radio
- Saves progress to `localStorage`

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
