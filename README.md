# MANE 2.0 — Real-Time 3D Hair Engine (Stage 1, independent layer)

Real-time 3D hair that runs **100% locally in Chrome** on an Apple Silicon Mac
(built for MacBook M5 Air). No cloud inference, no API keys, $0 running cost.
Hair is a separate layer: it only renders when you press **ADD HAIR**, and it
is designed to sit *after* a face-swap engine later (Deep-Live-Cam is **not**
connected yet — see the integration spec below).

**v2.0 is a fundamental rendering rebuild.** v1.0 drew 2D strand strokes on
canvas, which read as illustrated/hand-drawn. v2.0 renders real 3D hair:
~1,380 layered textured hair cards on a head proxy (Three.js / WebGL2) with
an anisotropic hair shader. The v1.0 build is preserved in `backup-v1/`.
Quality over preset count: 5 styles done properly instead of 37 drawn ones.

**Honest headline:** this is *not* photorealistic hair. It is the best of
three approaches benchmarked (see `benchmark/BENCHMARK.md`) and reads as
clumped, volumetric hair at webcam distance, but card edges can be spotted
at the silhouette/tips on close inspection and the hairline transition is
good, not invisible. Real camera + M5 performance are **unverified until
tested on the MacBook** — all build-environment testing was headless
Chromium with CPU (SwiftShader) GL.

## Launch

**Hosted:** repo `mane-hair-engine` → GitHub Pages:
**https://izaxneyyy.github.io/mane-hair-engine/**
Open the link in Chrome → **Start Camera** → allow camera → **ADD HAIR**.
To keep it like an app: Chrome menu → *Save and share / Create shortcut*
(or *Install page as app* if offered) → pin the shortcut to the Dock.

**Local:** serve the folder (camera needs HTTPS or `localhost`):

```bash
cd hair-engine && python3 -m http.server 8000
# open http://localhost:8000
```

First load downloads from CDNs, then runs locally: Three.js (unpkg
fallback), MediaPipe FaceLandmarker + selfie-multiclass segmentation models
(one-time, browser-cached). If a CDN/model can't load, the app says so in
the Camera panel and the demo head still works; if segmentation fails,
Replace mode is unavailable but Overlay still works.

### First run

1. Opens on a labelled **Demo head** (synthetic, moving) with **HAIR OFF**.
   Press **ADD HAIR** — 3D hair renders and follows the movement.
2. **Styles** — 5 hairstyles (below). Picking one applies live, no restart.
3. **Start Camera** for your real face. Original-hair mode defaults to
   **Replace** (segmentation conceals your own hair — a hairband holding
   yours back helps). **Overlay** blends softly; **Off** draws over all.
4. Tune length, volume, density, color, shine, frizz, curl, wave, hairline,
   parting, physics — all live.
5. Photo/video upload also works (face detection attempt + manual
   "Head position fix" sliders if no face is found).

URL params for testing:
`?hair=1&style=long-wavy&color=blonde&quality=high&section=styles&still=1`

## Architecture — hybrid 3D hair cards

Single `index.html`. The hair core (fiber textures, shader, groom builder)
is shared with `benchmark/haircore.js`.

- **Representation:** layered textured **hair cards** (the standard
  game/film real-time approach), procedurally groomed at runtime onto a
  **scalp ellipsoid head proxy**. Layers: inner volume / main body / outer
  detail / front locks / hairline root fringe / flyaways, plus a dark
  scalp cap underlayer that fills gaps between cards and ends at the
  hairline curve. Geometry is merged into **5 draw calls**, ~25k triangles.
- **Textures:** procedural fiber-clump alpha textures generated at runtime
  (straight / wavy / curly variants) — legally ours, no downloaded assets.
  Alpha-test + hash + mipmaps, anisotropy 4.
- **Shader:** custom anisotropic **Kajiya-Kay** specular (highlight band
  moves with head/light), root darkening, root-to-tip gradient, inner
  layers shaded darker, face-ellipse occlusion mask so cards don't cover
  facial features.
- **Pose:** MediaPipe FaceLandmarker gives landmarks + facial
  transformation matrix; the whole groom is one 3D object anchored to the
  head proxy, so yaw/pitch/roll keep real depth (side and three-quarter
  views hold up, unlike a 2D overlay).
- **Physics:** guide-curve secondary motion in the vertex shader —
  per-card sway amplitude by layer (main mass stays attached; ends, front
  locks, flyaways trail), rotation-lag inertia, spring/settle, gravity
  settle, wind. Not a strand simulation; no self-collision.
- **Original-hair concealment:** MediaPipe selfie-multiclass segmentation
  (256×256, hair class) drives **Replace** (conceal + blur fill),
  **Overlay** (soft blend), **Off**. Best-effort per frame; a segmentation
  failure never breaks the frame.
- **Sources:** demo head / webcam / uploaded photo-video, cover-fit
  compositing, contact shadow at the hairline.

### Anchor coordinate system (shared by all styles + the pipeline)

Origin = face center, `+x` right, `+y` up, `+z` toward camera,
unit = half face width. Scalp ellipsoid `rx 1.03, ry 1.27, rz 1.06`,
center `y +0.14`; forehead hairline `phi ≈ 0.92`, temples `phi ≈ 1.15`;
ears at `(±0.99, +0.05)` — `earClear` styles end side hair above them.
Every style asset is defined against this anchor (`pipeline/asset-schema.json`),
so Blender-authored GLB grooms can later replace procedural ones with no
renderer changes.

### The 5 style assets

| id | Name | Groom | Material | Physics |
|----|------|-------|----------|---------|
| `long-straight` | Long Straight | bottom 2.7, wave 0.05, center part, blunt 0.5 | straight tex, shine 0.85, specExp 90 | sway 0.75, stiffness 1.15 |
| `long-wavy` | Long Wavy (default) | bottom 2.6, wave 0.75, part 0.25 | wavy tex, shine 0.6, specExp 70 | sway 1.0, stiffness 1.0 |
| `long-curly` | Long Curly | bottom 2.15, curl 1, width 1.42, top 0.56 | curly tex, shine 0.42, specExp 42 | sway 0.85, stiffness 1.25 |
| `medium-layered` | Medium Layered | bottom 1.55, wave 0.4, layerVar 0.38, lockLen 0.72 | wavy tex, shine 0.62, specExp 66 | sway 0.95, stiffness 1.0 |
| `natural-short` | Natural Short | bottom 0.02, taper 0.35, spike 0.22, earClear | straight tex, shine 0.5, specExp 60 | sway 0.35, stiffness 1.5 |

9 preset colors (black → white) + custom hex. Sliders scale the asset live:
length, volume, side volume, density, hairline, parting, scale, shine,
frizz, curl, wave; physics: movement, gravity, spring, wind.

## Benchmark summary (`benchmark/BENCHMARK.md`)

Same long-wavy style/head/pose, three approaches, headless screenshots:

- **A — 3D hair cards (chosen):** best realism — clump grouping, layered
  depth, fibrous silhouette, anisotropic highlight, real volume in
  rotation. Heaviest fragment cost on CPU GL (alpha-tested overdraw);
  trivial on a real GPU (~25k tris, 5 draw calls). Still not photoreal.
- **B — 11,000 WebGL line strands:** fine fibers but reads as a flat
  curtain — no clumps, no internal shadow, hard hairline, 1px aliasing.
  Useful only as a flyaway layer (v2.0 uses thin cards for that).
- **C — 30 layered shells:** worst — smooth helmet/blob, hard silhouette,
  long hair impossible. Rejected.
- **Neural (HairFastGAN / Barbershop / diffusion):** assessed, not used
  per-frame — 0.41 s/frame on an A100 at best, CUDA/NVIDIA-only,
  non-commercial weights; photo tools, not a real-time layer. AI is used
  only where genuinely real-time: MediaPipe tracking + segmentation.
- **Renderer:** WebGL2 over WebGPU (maturity, zero needed features at this
  triangle count) and native Metal (breaks the $0 single-web-app model).

## Performance modes

| Mode | Scalp cards (+ locks/fringe/flyaways) | Use |
|------|----------------------------------------|-----|
| Performance | ~460 | Fastest; weak GPUs |
| Balanced (default) | ~1,050 | Everyday |
| High Quality | ~1,550 | Best look; intended for M-series |

Auto-quality (on by default) steps down a tier if average FPS stays under
24 (camera/photo sources). Performance panel shows FPS, avg FPS, frame ms,
tracking confidence, card count, draw calls. **M5/Chrome FPS is unverified**
— headless CPU-GL numbers only rank approaches; they don't predict the GPU.

## Implemented / partial / experimental / not implemented

**Implemented (verified headless: demo head + test views):**
- 3D card groom (6 layers + scalp cap), anisotropic shader, root darkening,
  face-ellipse occlusion, merged geometry (5 draw calls)
- 5 style assets on the shared anchor; live style/color/slider changes
- ADD HAIR on/off (off by default — hair never appears automatically),
  Remove Hair, mirror, fullscreen, reset
- Guide-curve secondary physics (sway, rotation lag, spring, gravity, wind)
- MediaPipe tracking + selfie-multiclass segmentation wiring with visible
  status and honest error states; Replace / Overlay / Off modes
- Demo head, photo/video upload + manual head alignment
- Quality tiers + auto-degrade; performance panel
- `window.ManeEngine` API (below)

**Partial / unverified until user tests on the MacBook:**
- **Real webcam tracking, hairline fit, and Replace concealment on a real
  face/head of hair** — code complete, but no camera exists in the build
  environment. First real check is opening the link and pressing
  Start Camera. Expect possible hairline/scale tuning after that.
- **M5 frame rate** at each quality tier (see above).
- Segmentation edge quality around ears/shoulders/long original hair.

**Experimental:**
- Procedural groom quality itself: card edges at silhouette/tips and a
  faint darker root band are known artifacts, not bugs to report.
- Appearance sliders (brightness/contrast/warmth/smoothing-lite) are
  preview adjustments, not AI retouching.

**Not implemented:**
- Photorealistic / generative hair (see benchmark for why neural is out).
- Blender-authored assets: `pipeline/` documents + scripts the asset-prep
  pipeline, but Blender is unavailable in the build VM, so **no Blender
  step has been executed**; runtime grooms are procedural equivalents.
- Deep-Live-Cam connection (API ready, not wired — spec below).
- Strand-level simulation, self-collision, body/shoulder matte,
  ear-accurate occlusion, depth estimation.
- Virtual camera output (OBS/Zoom) — would need a native wrapper.
- More styles (braids, buns, ponytails, bangs…) — deliberately cut in
  v2.0 for quality; add back only as proper card assets.

## Deep-Live-Cam integration spec (Stage 2 — not connected)

Pipeline: `WEBCAM → FACE SWAP → PROCESSED FRAME → FACE/HEAD ANALYSIS →
HAIR → OCCLUSION/COMPOSITE → FINAL OUTPUT`. MANE implements everything
from "processed frame" onward and is face-identity agnostic: it fits hair
from landmarks/pose of whatever frame it is given, so a swapped face gets
hair fitted to *that* face. Pass **landmarks computed on the swapped
frame**, not the original webcam frame.

### JS API (available now, `window.ManeEngine`, version `2.0.0`)

```js
// Feed one processed (e.g. face-swapped) frame, get composited canvas back.
// source: HTMLCanvasElement | HTMLVideoElement | HTMLImageElement
const outCanvas = window.ManeEngine.processFrame(source, {
  width: 1280, height: 720,   // optional; defaults to source size
  hair: true,                 // false = pass frame through untouched
  landmarks: faceLandmarks478, // PREFERRED: MediaPipe normalized [{x,y,z}...]
  // OR head: { cx, cy, hw, hh, roll, yaw, pitch } in source pixels
  // OR neither: centered estimate (conf 0; manual sliders apply)
});
// NOTE: returned canvas is REUSED between calls — copy it to keep a frame.
// processFrame renders hair only; Replace-mode segmentation concealment
// runs in the app's own camera loop, not inside processFrame.

window.ManeEngine.setStyle('long-wavy');  // id from listStyles(); unknown id -> long-wavy
window.ManeEngine.setColor('blonde');     // preset id or '#rrggbb' (custom)
window.ManeEngine.setHair(true);          // ADD HAIR on/off
window.ManeEngine.setParams({ length: 1.2, volume: 1.1, movement: 0.8 });
  // params: length volume density sideVolume hairline parting scale
  //         shine frizz curl wave movement gravity spring wind
  //         headX headY headScale brightness contrast warmth smoothing
window.ManeEngine.getState();
  // { version:'2.0.0', source, hairOn, style, color, quality,
  //   replaceMode, params:{...}, tracker, segmentation,
  //   trackingConfidence, fps, cards }
window.ManeEngine.listStyles();
  // [{ id, name, category, desc } x5]
```

### Integration options for Stage 2

1. **Same-page:** run the swap in/near the browser, call `processFrame`
   per frame with the swapped canvas + fresh landmarks. Simplest.
2. **Local bridge:** Deep-Live-Cam (Python) streams frames to the page over
   a localhost WebSocket; page displays/composites. Keeps both unmodified.
3. **Photo/video mode today:** export a swapped clip, load it via upload —
   works right now, no integration needed.

## Repo layout

```
index.html          the whole app (hair core + UI + tracking + API)
benchmark/          BENCHMARK.md, bench-a/b/c.png, bench.html, haircore.js
pipeline/           asset-prep docs (README.md), blender_groom.py entry
                    point -> blender_groom_to_cards.py, asset-schema.json
backup-v1/          v1.0 as shipped (drawn strands) — preserved, do not edit
```
