![Vibe coded](https://img.shields.io/badge/VIBE_CODED-ff2d78?style=for-the-badge)

# Meridian

A single-file, interactive WebGL render of a black hole adrift in a procedural
galaxy. No build step, no dependencies to install — one HTML file.

**Live:** <https://ushxjej.github.io/Meridian/>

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
- A ringed gas giant with shader-driven banding, a storm oval, and rings that
  cast real shadows across the planet.

## Gallery

![Wide view — the hole, its disk, and a ringed gas giant beyond](shots/01-wide-view.png)
*Establishing shot: the hole, its disk, and the ringed gas giant — one scene, raymarched end to end, no backdrops.*

![Einstein ring](shots/02-einstein-ring.png)
*Close approach: light from sources behind the hole wraps into a complete ring around the shadow.*

![Lensed disk](shots/03-lensed-disk.png)
*Tilted view: the far side of the disk is lifted above the shadow by lensing — the effect that made Gargantua famous.*

![Doppler beaming](shots/04-doppler-beaming.png)
*Doppler beaming: the approaching limb of the disk burns white-hot while the receding side dims.*

## Controls

Drag to orbit, scroll to zoom. An intro dolly hands the camera over after a
few seconds; grabbing mid-dolly cancels it.

## How it was made

- **One file.** three.js r186 via an import map from a CDN; everything else —
  geometry, noise, lighting — is generated in the page. No textures are
  loaded at all.
- **The lens** is a fullscreen raymarch: 600 integration steps per pixel over
  Schwarzschild null geodesics, with a stylized lens-strength multiplier
  (`LENS_K = 2.2`) that exaggerates the background warp while keeping the
  shadow and photon ring at their correct capture geometry.
- **Off-screen lens exits** are filled from a sky cubemap baked from the
  camera's own position every other frame, so the sky continues seamlessly
  past the screen edge instead of fading to black.
- **Post chain:** 2× supersampled MSAA targets, bloom, vignette, a faint
  chromatic-aberration fringe, and an 8-bit output dither that keeps dark
  gradients from banding.
- **The galaxy and gas giant** are fragment-shader noise (fBm): bands, dust
  lanes, storms, and ring density are all computed per pixel.

## Performance notes

The raymarch runs on every pixel behind the hole at 2× supersampling — this
is deliberately GPU-heavy and tuned for a recent gaming GPU. On weaker
hardware, lower the `SS` constant (supersampling) or `STEPS` (march budget)
near the top of the shader section.

## Honest caveats

This is a stylized render, not a physics simulation: lens strength, disk
density, and the noise fields are artistic choices tuned for looks — though
the shadow radius and photon ring remain geometrically correct Schwarzschild
capture cross-sections.