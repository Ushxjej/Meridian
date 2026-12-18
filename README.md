![Vibe coded](https://img.shields.io/badge/VIBE_CODED-ff2d78?style=for-the-badge)

# Meridian

A single-file, interactive WebGL render of a black hole adrift in a procedural
galaxy. No build step, no dependencies to install — one HTML file.

**Live:** <https://ushxjej.github.io/Meridian/>

## Changelog

**2026-12-18 — cube axis folded into Low.** The sky-cube A/B (Default's
2048 cube baked every other frame vs a 1024 cube baked every 3rd frame)
showed no visible difference beyond the stars around the hole, which are
cubemap fills by construction (their exits leave the frustum): coarser and
brighter at 1024, finer and dimmer at 2048. The screen-buffer sky outside
that annulus is identical across tiers.
The hard cutoff the 1024 cube exposed was the scene-to-cubemap crossfade, not
the cube: its window is fixed at 3% of bentUv, which compresses below one
pixel near the shadow where the exit gradient steepens. The window now
scales with the per-pixel gradient (`fwidth`), keeping the blend ~24px in
screen space. Low bakes a 1536 cube: at 1024 the fill sprites over-size 3x
and read as bright beads, while 1536 keeps the fill within the default's
fidelity at a 2.7x cheaper bake axis. Default keeps 2048.

**2026-12-18 — tiers reduced to Default and Low.** The 2× High tier is
gone: on the test panel it read soft and blurry for reasons still
undiagnosed (a buffer-size readout is pending), and 1.5× already
supersamples the whole post chain. The tuned default look — 1.5×
supersampling, 600-step march, every-other-frame sky bake — is now the top
preset, renamed **Default**; **Low** keeps 1× / 350 steps / every-3rd-frame
bake. Saved settings migrate: High, Balanced and Original all map to Default.

**2026-12-18 — bloom spread equal across quality tiers.** UnrealBloomPass's
blur taps are fixed in texels, so the glow's angular width fell as 1/SS:
higher tiers rendered a smaller, tighter-skirted bloom than Balanced. The
kernel offsets now scale with the supersampling factor, anchored so Balanced
keeps the tuned spread exactly. Bloom width is now tier-invariant; tiers
differ only in AA sharpness, march cap, and bake cadence.

**2026-12-18 — star brightness equal across quality tiers.** Star specks are
rasterized at a fixed pixel size, so raising supersampling shrank their
angular footprint and the sky's light — and the bloom skirt it feeds — fell
as 1/SS²: High rendered a visibly darker picture than Balanced or Low. The
point scale now tracks the supersampled buffer, anchored so Balanced keeps
the tuned 1.5× look exactly. Tiers now differ only in AA sharpness, march
cap, and bake cadence; High is the same picture at 2× resolution.

**2026-12-18 — quality tiers in the GFX menu.** A High / Balanced / Low row
joins the graphics panel. High renders the same picture at 2× supersampling;
Balanced keeps the current defaults; Low runs 1× supersampling (2.25× fewer
shaded samples), caps the geodesic march at 350 steps, and re-bakes the sky
cubemap every 3rd frame. Simulating the integrator over the whole 60–2800
orbit clamp showed no ray needs more than 349 steps, so that cap is lossless
in practice — Low's speed comes from the pixel-count and bake axes, not the
step axis. Presets persist with the other settings; `?ss=` still pins
supersampling above any preset.

**2026-12-18 — emission nebula.** A dense, multi-hue nebula seated on the
galactic band, 52° along it from the bulge past the hole's far side:
domain-warped ridged fBm in H-alpha magenta / O-III teal / sulfur gold, on a
sky-locked shell drawn under the dust rift — the dust carves dark lanes
through it — and on the lensed background layer, so its light bends around
the shadow like the starfield's. The fBm is skipped outside the cloud's
angular envelope, so the extra cost tracks the visible cloud, not the sky.

**2026-12-18 — performance pass.** ~4× cheaper on the same hardware, with
the picture visually unchanged:

- The vignette, chromatic-aberration, and tonemap/sRGB output passes are
  fused into one fullscreen pass — two fewer round-trips of the
  supersampled HDR buffer per frame.
- Adaptive weak-field stepping in the geodesic integrator: rays whose next
  few Rs of path cannot reach the accretion disk take proportionally longer
  steps — 2.0× fewer steps per frame, shadow and capture geometry unchanged,
  background shift ≤29 SS texels and spatially coherent.
- Default supersampling lowered 2× → 1.5×, with a `?ss=` URL override:
  `?ss=2` restores the original look, `?ss=1` for the weakest GPUs.

## Performance notes

**Why this is GPU-heavy.** The picture is not a warped texture: every pixel
behind the hole integrates a null geodesic through the Schwarzschild metric —
up to 600 integration steps per pixel per frame, each re-evaluating the
curvature and, inside the disk slab, sampling a volumetric density field.
Cost therefore scales with pixel count × step count × noise evaluations:

- **Supersampling** (`SS`) multiplies the pixel count to keep the shadow
  edge and photon ring clean: 1.5× by default, set by the GFX panel's quality
  preset (Default 1.5×, Low 1×); appending `?ss=1` … `?ss=2` to
  the URL pins it above any preset.
- **The disk is volumetric, not a flat plane** — density noise is sampled
  along the ray instead of read from a texture.
- **The post chain** (bloom, a fused vignette/aberration/tonemap grade, then
  the output dither) is additional fullscreen passes over the supersampled buffer.
- **The sky cubemap** that fills off-screen lens exits is re-baked from the
  camera every other frame.

It is tuned for a dedicated GPU. Integrated graphics will suffer — the
march saturates them almost immediately — but the page still runs; on weaker
hardware open the GFX menu and pick the **Low** preset: 1× supersampling is
the largest win with the softest visual cost, and the preset also caps the
march at 350 steps (simulated lossless over the whole orbit clamp) and slows
the sky re-bake. `?ss=1` in the URL still pins supersampling without the menu.

## What you're looking at

- A black hole rendered by raymarching null geodesics: every pixel behind the
  hole is a light ray integrated through curved spacetime, so the starfield
  genuinely lenses around the shadow instead of being a texture warp.
- A volumetric accretion disk (3–10 Schwarzschild radii) with relativistic
  Doppler beaming — the approaching limb burns brighter — inner-glow
  scattering, and clumped turbulent density.
- A procedural galaxy: layered starfields, a dust-rift shell carving the
  galactic band, a warm bulge glow, and a distant globular cluster, all
  generated at load time.
- A dense emission nebula seated on the galactic band: tangled
  domain-warped filaments in magenta/teal/gold with HDR knots, carved by the
  dust rift and lensed around the shadow with the rest of the background.
- A ringed gas giant with shader-driven banding, a storm oval, and rings that
  cast real shadows across the planet.

## Gallery

![Wide view — the hole, its disk, and a ringed gas giant beyond](shots/01-wide-view.png)

![Einstein ring](shots/02-einstein-ring.png)

![Lensed disk](shots/03-lensed-disk.png)

![Doppler beaming](shots/04-doppler-beaming.png)

## Controls

Drag to orbit, scroll to zoom. An intro dolly hands the camera over after a
few seconds; grabbing mid-dolly cancels it.

The GFX button (bottom left) opens the graphics panel: quality presets
(Default / Low) and looks controls. Settings persist; `?ss=` in the
URL pins supersampling above any preset.

## How it was made

- **One file.** three.js r186 via an import map from a CDN; everything else —
  geometry, noise, lighting — is generated in the page. No textures are
  loaded at all.
- **The lens** is a fullscreen raymarch: 600 integration steps per pixel over
  null geodesics in a stylized Schwarzschild-like metric, with a lens-strength
  multiplier (`LENS_K = 1.7`) that exaggerates the background warp. The shadow
  and photon ring remain the exact capture geometry of that metric — 1.7× the
  real Schwarzschild cross-section (`b_crit = 2.6·LENS_K` Rs, not 2.6 Rs).
- **Off-screen lens exits** are filled from a sky cubemap baked from the
  camera's own position every other frame, so the sky continues seamlessly
  past the screen edge instead of fading to black.
- **Post chain:** supersampled MSAA targets (quality-tier driven,
  1.5× default, `?ss=` URL pin),
  bloom, a fused vignette +
  chromatic-aberration + ACES/sRGB grade, and an 8-bit output dither that
  keeps dark gradients from banding.
- **The galaxy and gas giant** are fragment-shader noise (fBm): bands, dust
  lanes, storms, and ring density are all computed per pixel.

## Honest caveats

This is a stylized render, not a physics simulation: lens strength, disk
density, and the noise fields are artistic choices tuned for looks — though
the shadow radius and photon ring remain the exact capture cross-section of
the metric the integrator solves (Schwarzschild scaled by `LENS_K`, hence
1.7× wider than the real thing).

The warped region also never resolves into a finite ring on screen at the
supported zoom range. Background bend above ~5° reaches out to ~40 Rs of
impact parameter, and the orbit clamp keeps the camera within 4.3–200 Rs, so
at every distance the distortion extends past the frame edge: zooming out
shrinks the shadow, disk and Einstein ring inside an always-warped sky. A
visible warp boundary would need distances past `maxDistance`.