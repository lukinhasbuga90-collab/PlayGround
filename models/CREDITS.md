# Model and asset credits

## Solaris Amberline 5

- Asset: **MMC Generic Small SUV Car**
- Author: **MMC Works** (https://sketchfab.com/mmcworks)
- Source: https://sketchfab.com/3d-models/mmc-generic-small-suv-car-5db696c6ed5d4bdc87905c1040fa072a
- License: **CC-BY-4.0** (http://creativecommons.org/licenses/by/4.0/)
- Local file: `models/solaris_amberline_5.glb.gz` (original filename `mmc_generic_small_suv_car.bin`)

Modifications for FlexDrive Car Simulator: the model was re-oriented, scaled and re-centred for the simulator's vehicle conventions; its materials were retuned for the day/dusk/night lighting, a recolourable body paint material was added, emissive headlamp/tail-lamp materials were added, and its body panels were prepared for the soft-body deformation system. For mobile publishing, geometry was welded and unused vertex data pruned (triangle count unchanged), and embedded textures were resized to 1024×1024 WebP. The GLB is gzip-compressed on disk and expanded at load time by the game. Attribution is also embedded in the GLB asset metadata and shown in the in-game Credits view.

## Other vehicles

These models were supplied for the project and converted for the simulator. No external license or source URL was provided with them, so they are listed as supplied assets:

- **R8 V10** — `models/r8.obj.gz` (OBJ export by Luxion KeyShot) + `models/r8.mtl`; `models/r8-lite.obj` is a simplified runtime proxy. Compressed for publishing by removing unused UVs, rounding coordinates and gzip-compressing the OBJ.
- **GT86** — `models/gt86.glb.gz`, converted from a supplied `.blend`. Optimised for publishing by welding vertices and pruning unused vertex attributes, resizing the livery atlas from 2048² to 1024² JPEG, and gzip-compressing the GLB (triangle count unchanged).
- **SPORT Concept** — `models/sportcar.glb.gz`, converted from a supplied `sportcar.blend`. Optimised by welding geometry and pruning unused vertex attributes, and gzip-compressing the GLB (triangle count unchanged).
- **Hatch Concept 2016** — `models/hatch.glb.gz`, converted from the supplied Hatch Concept source OBJ/texture set. Optimised by welding geometry, converting the 512² textures to WebP, and gzip-compressing the GLB (triangle count unchanged).
- **CGT Sedan** — `models/cgt_sedan_car_005.obj.gz` + `models/cgt_sedan_car_005.mtl`, supplied Blender 4.1 OBJ. Compressed for publishing by removing unused UVs, rounding coordinates and gzip-compressing the OBJ.

## Map, environment and audio

The Summit Motorway, City district, Crash Lab proving ground, Summit Ring toll plaza, Nordschleife-inspired circuit, festival sky, procedural textures, particle effects and Web Audio engine/weather/crash sounds are original to FlexDrive Car Simulator.

## Libraries

- **three.js r160** — MIT License (https://threejs.org), vendored under `vendor/three/` (core, GLTFLoader, OBJLoader, post-processing and buffer utilities) so the game does not depend on a CDN at runtime.
- **fflate** — MIT License (https://github.com/101arrowz/fflate), vendored as `vendor/fflate.js` and loaded only as a gzip fallback when `DecompressionStream` is unavailable.
