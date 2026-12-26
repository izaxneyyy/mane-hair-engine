# MANE — Real-Time Hair Engine v1.0 (Stage 1)

A real-time AI hair rendering extension that runs **100% locally in Chrome**
on an Apple Silicon Mac (built for MacBook M5 Air). No cloud inference,
no API keys, $0 running cost. Hair is an independent layer: it only renders
when you press **ADD HAIR**, and it is designed to sit *after* a face-swap
engine later (Deep-Live-Cam is **not** connected in Stage 1).

## Launch

**Hosted (intended route):** single `index.html` in its own GitHub repo
(`mane-hair-engine`) → GitHub Pages → open the link in Chrome → add to Dock.

**Local:** open `index.html` in Chrome, or serve the folder:

```bash
cd hair-engine && python3 -m http.server 8000
# open http://localhost:8000
```

Camera access needs HTTPS or `localhost` (browser rule). GitHub Pages is
HTTPS, so the hosted link works. On first load the app downloads the
MediaPipe FaceLandmarker model (~4 MB, one time, then cached by the
browser); all tracking after that is local. If the model can't load, the
app says so in the Camera panel and the demo head / photo mode still work.

### First run
1. The app opens on a clearly-labelled **Demo head** (synthetic, turning and
   tilting) with **HAIR OFF**. Press **ADD HAIR** to see hair render and
   follow the movement.
2. **Styles** — 37 hairstyles, search + All/Female/Male/Fantasy filters.
   Picking a style applies it live.
3. **Camera → Webcam** (or Start Camera) for your real face.
4. **Camera → Test with photo / video** to feed in any frame — e.g. a
   face-swapped result — and add hair on top of it.
5. Tune length, volume, density, color, shine, frizz, curl, wave,
   hairline, parting, physics — everything updates live, no restart.

URL params for testing: `?hair=1&style=bob&color=blonde&quality=high&section=styles&still=1`

## Architecture (modular, one file)

`index.html` is organized in numbered modules with clear boundaries:

| # | Module | Responsibility |
|---|--------|----------------|
| 1 | State & style registry | Data-driven hairstyle library (add a style = add one `S(...)` row) |
| 2 | Color system | Presets + custom color, shade derivation |
| 3 | Head-frame geometry | Local head coordinates (x ±1 = temples, y −1 = hairline, +1 = chin), roll/yaw/pitch transform, silhouette + hairline + scalp-cap paths |
| 4 | Strand physics | Guide-strand springs: gravity, inertia from head velocity/rotation, sway, settle; ponytail/braid pendulum |
| 5 | Hair renderer | Layered mass silhouettes (back mass → scalp cap → front locks), gradient shading, 380–1,700 individual strand strokes clipped inside the mass, highlight strands, flyaways, hairline contact shadow + edge blend, parting line, fringe detail, braids/bun/ponytail ribbons |
| 6 | Demo head & compositing | Synthetic animated head; cover-fit source drawing; face-oval occlusion |
| 7 | Tracking & sources | MediaPipe Tasks Vision FaceLandmarker (CDN ES module, **GPU delegate → CPU fallback**, jsDelivr → unpkg fallback), head pose from landmarks, temporal smoothing + prediction, confidence, hold-last-state on tracking loss; webcam / upload / demo sources |
| 8 | Render loop | FPS/avg/latency/confidence panel, quality tiers, auto-degrade |
| 9 | UI wiring | Left nav sections, style picker with rendered silhouette icons, sliders |
| 10 | External frame API | `window.ManeEngine` (below) |

**Occlusion:** back hair is drawn, then the face oval (from landmarks) is
re-drawn over it, then front locks are clipped *outside* the face oval —
so long hair falls in front of shoulders but never covers facial features.
Yaw shifts the hair mass and parting so side turns don't look front-facing.

**Performance:** strand strokes are batched by shade into single canvas
paths; quality tiers (Performance ~380 / Balanced ~850 / High ~1,700
strands) plus auto-degrade if FPS stays under 24. Canvas is capped at
1.5× device pixel ratio.

## Implemented / Partial / Not yet (honest list)

**Implemented and tested (headless Chromium, demo mode):**
- Demo head with turning/tilting/roll; hair follows, physics lag + settle
- 37 styles with distinct silhouettes (20 female, 12 male, 5 fantasy),
  grouped picker with search/filter, rendered icons
- ADD HAIR on/off (off by default), Remove Hair, Mirror, Fullscreen, Reset
- Live customization: length, volume, side volume, density, scale,
  hairline, parting, shine, frizz, curl, wave; 9 preset colors + custom
- Physics controls: movement, gravity, spring/settle, wind
- Appearance: brightness, contrast, warmth, smoothing-lite (soft-focus,
  labelled as such — not AI retouching)
- Performance panel (FPS, avg FPS, frame ms, tracking confidence),
  quality tiers + auto-degrade
- Photo/video upload with face detection attempt + manual head alignment
- `window.ManeEngine` external API (tested via `processFrame`)
- Tracker loading with visible status + honest error state

**Partial / needs real-device verification:**
- **Webcam + MediaPipe tracking** — code is complete (GPU→CPU fallback,
  smoothing, confidence, hold-on-loss) but could not be camera-tested in
  the build environment, and the model CDN was unreachable from the
  sandbox, so the *error path* is what was verified headlessly. First
  real check happens when the app is opened on the MacBook.
- Hairline/occlusion quality on a real face (vs demo head) — geometry is
  landmark-anchored, but tuning may be needed after first camera use.
- FPS on M5 — headless CPU rendering measured ~2–5 ms/frame; real Chrome
  on Apple Silicon should be far faster, but that is unverified.

**Not yet (Stage 2+):**
- Deep-Live-Cam connection (API ready, see below — not wired)
- True generative/photorealistic hair. Stage 1 hair is **strand-rendered**
  (mass + hundreds of strand strokes + physics): coherent and animated,
  but stylized, not indistinguishable from real hair.
- Person segmentation (hair behind shoulders on camera relies on the
  face-oval occlusion trick, not a full body matte)
- Ear-accurate occlusion (approximated), depth estimation
- Virtual camera output (OBS/Zoom) — would need a native wrapper
- Makeup/beauty engine (Appearance is preview adjustments only)

## Deep-Live-Cam integration spec (Stage 2)

Pipeline: `WEBCAM → FACE SWAP → PROCESSED FRAME → FACE/HEAD ANALYSIS →
HAIR → OCCLUSION/COMPOSITE → FINAL OUTPUT`. MANE already implements
everything from "processed frame" onward and is face-identity agnostic:
it re-derives landmarks/head pose from whatever frame it is given, so a
swapped face with different proportions gets hair fitted to *that* face.

### JS API (available now)

```js
// Feed one processed (e.g. face-swapped) frame, get composited canvas back.
// source: HTMLCanvasElement | HTMLVideoElement | HTMLImageElement
const outCanvas = window.ManeEngine.processFrame(source, {
  width: 1280, height: 720,        // optional; defaults to source size
  hair: true,                      // false = pass frame through untouched
  landmarks: faceLandmarks478,     // PREFERRED: MediaPipe normalized [{x,y,z}...]
  // OR head: { cx, cy, hw, hh, roll, yaw, pitch } in source pixels
  // OR neither: centered estimate (manual alignment sliders apply)
});
// NOTE: returned canvas is reused between calls — copy it to keep a frame.

window.ManeEngine.setStyle('long-wavy');     // any id from listStyles()
window.ManeEngine.setColor('blonde');        // preset id or '#rrggbb'
window.ManeEngine.setHair(true);             // ADD HAIR on/off
window.ManeEngine.setParams({ length: 1.2, volume: 1.1, movement: 0.8 });
window.ManeEngine.getState();   // {version, source, hairOn, style, color,
                                //  quality, params, tracker,
                                //  trackingConfidence, fps}
window.ManeEngine.listStyles(); // [{id, name, category}...] (37)
```

### Integration options for Stage 2
1. **Same-page:** run the swap in/near the browser, call `processFrame`
   per frame with the swapped canvas + fresh landmarks. Simplest.
2. **Local bridge:** Deep-Live-Cam (Python) streams frames to the page over
   a localhost WebSocket; page replies with composited frames or displays
   them for screen capture. Keeps both apps unmodified internally.
3. **Photo/video mode today:** export a swapped clip, load it via
   *Test with photo / video* — works right now, no integration needed.

Whichever route: pass **landmarks computed on the swapped frame**, not the
original webcam frame, so hairline/parting fit the swapped face.

## Testing done for v1.0
Headless Chromium (Playwright) against the real file: JS syntax, zero page
errors, demo renders + animates, ADD HAIR toggle on/off (badge + pixels),
style switching changes silhouette (8 styles screenshot-compared), color
change, length slider, section switching, style-card/color-swatch clicks,
`processFrame` API round-trip, tracker load attempted with visible status.
Camera itself untested (no camera in build environment) — see Partial list.
