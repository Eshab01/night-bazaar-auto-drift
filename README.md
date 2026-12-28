# Night Bazaar Auto Drift

A 3D auto-rickshaw drift game in Three.js, in one self-contained HTML file. Drift a green-and-yellow auto around a rain-slick night town: an 8x8 street grid around a clock-tower bazaar plaza, neon signs, market stalls, string lights and pedestrians.

**Play:** https://eshab01.github.io/night-bazaar-auto-drift/

**Install as an app:** open the link on your phone and tap **Install app** on the start card (or your browser's Install / Add to Home Screen option). It installs as a PWA with its own icon, runs full screen, and works offline after the first load.

## Controls

- Arrow keys or WASD: drive
- Space: drift
- R or the Restart button: restart
- H: horn (pedestrians dive out of the way)
- M: big map
- Touch pads on phones: steer, gas, brake, drift

## The map

The top-left minimap keeps the auto in the centre. Drag to pan, pinch or scroll to zoom, tap any street to mark a destination, and the blue route follows the roads on the map and as a glowing chevron ribbon on the street itself. The Job button picks a random fare across town.

## Physics

Hitting people, stalls and lamp posts slows the auto. People get bumped under it at low speed or fly off at higher speed, then get up angry and walk away. Stalls shatter into planks, canopy shards and rolling goods. Lamp posts topple or snap, flicker and go dark.

## Graphics

High-poly auto with round body, curved canopy and spoked wheels; canvas textures for cracked asphalt and painted old walls; GPU instancing for string lights, stalls and people; procedural moonlit HDRI; PBR clearcoat paint, chrome and rough wet road; emissive neon, windows and tail lights with bloom; volumetric headlight beam in fog; planar reflections in the wet road; tyre smoke and rain particles; background-only motion blur at speed. A frame-rate governor turns off the beams, reflections and motion blur first if fps drops, so it stays smooth on phones.

## Run locally

Open `index.html` in a browser. No build step, no dependencies to install, Three.js is inlined.
