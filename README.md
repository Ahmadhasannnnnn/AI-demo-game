# Urban Chaos — playable browser prototype

A small, self-contained Three.js open-city sandbox prototype. The city is generated procedurally in the browser; there are no external model or texture files.

## Run it

The page loads Three.js 0.128.0 from cdnjs, so an internet connection is required when the page is opened. For local desktop testing:

```bash
cd urban-chaos
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a current browser. For Android and iOS, upload the folder to any static HTTPS host (for example, GitHub Pages, Netlify, or Vercel) and open the hosted URL. WebGL must be enabled. Landscape orientation is recommended.

## Controls

### Touch

- Left virtual stick: walk / run according to stick distance.
- Drag the right side of the screen: rotate the camera.
- Jump, Run, Aim, Fire, and Crouch buttons: on-foot actions.
- The contextual **USE** button: start a nearby job, enter a nearby parked car, collect a package, or exit the current car.
- While driving: left / right steering, GO, BRAKE / reverse, handbrake, and EXIT.

### Keyboard and mouse

- `W A S D` or arrow keys: move / drive / steer.
- Mouse drag on the 3D view: rotate the camera.
- `Shift`: sprint.
- `Space`: jump on foot; handbrake while driving.
- `E` or `Q`: interact / enter / exit.
- `F`: fire the service pistol; `R`: reload; `G`: melee.
- `Esc`: pause.

## Included systems

- Seamless, procedurally built city grid with Downtown, Residential, Industrial, Shopping, and Countryside zones.
- Third-person player controller with walking, sprinting, jumping, crouching, camera rotation, and simple procedural limb animation.
- Enterable parked vehicles with basic acceleration, braking, reverse, steering, and collisions.
- Lightweight straight-road traffic and wandering / fleeing pedestrians.
- Wanted stars and simplified police pursuit / cooldown.
- Four mission markers, a delivery timer, race checkpoints, cash pickups, health, respawn, minimap, speed readout, pause menu, and day/night lighting changes.
- Touch-first HUD and controls, desktop keyboard/mouse support, pixel-ratio cap, instanced repeated scenery, fog, and distance-based visibility.

## Prototype scope and limitations

This is a playable foundation, not a finished commercial open-world game. City buildings and characters are low-poly procedural placeholders rather than production GLB assets. Buildings are exterior-only (no walkable interiors); vehicle and character animations are simple procedural approximations; traffic and pedestrian behavior are intentionally lightweight; police do not use full navigation or advanced search tactics; and there is no online save system, multiplayer, full weapon inventory, or mission narrative campaign. The pistol is a basic forward-direction hitscan prototype. Performance depends on the phone, browser, GPU, and screen resolution; the 30 FPS target is not guaranteed across all devices.

The source is intentionally kept in one HTML file to make it easy to host and iterate on. The game does not require an app installation.
