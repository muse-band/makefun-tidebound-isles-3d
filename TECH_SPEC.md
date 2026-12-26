# TECH_SPEC
Engine lock: Three.js r158 vendored as game/vendor/three.min.js (RULES: static game/, no network, vendor *.min.js). Single authored file game/index.html.
Rendering: WebGL, PBR MeshStandardMaterial, directional sun + 2048 shadow map, hemisphere fill, gradient sky dome, fog, ACES tone mapping, sRGB output.
Materials: canvas-generated albedo/roughness/bump (grass-dirt detail, plaster, stone, roof shingle, wood, lighthouse stripes); terrain vertex colors by height/slope + detail maps; no flat ambient, no bare primitives as final art.
Perf: instanced trees/rocks/lamps/fences/grass tufts, shared geometries/materials, draw calls target <150 (reported in ?test=1), pixel ratio capped 1.5, shadow camera follows player.
Playtest: ?test=1 drives the quest chain headlessly, asserts 6 deliveries, bounds, no NaN, writes PASS into document.title. Screenshots via headless Chrome ?shot=1..4, real renders.
