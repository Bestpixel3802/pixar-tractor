<h1 align="center">Pixar Tractor - Physically Based Render Engine for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Pixar Tractor - global illumination, subsurface scattering, ray tracing, film rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pixar Tractor on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://bestpixel3802.github.io/pixar-tractor/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pixar Tractor

Pixar Tractor is Pixar's physically based rendering engine built for feature film production. It handles global illumination and ray-traced subsurface scattering, and runs on Windows workstations tied to a render farm or local node.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2) |
| CPU | 8-core x86-64 | 16-core x86-64 or dual-socket |
| RAM | 32 GB | 128 GB |
| GPU | OpenGL 4.5, 8 GB VRAM | RTX-class, 24 GB VRAM |
| Storage | 500 GB SSD | 2 TB NVMe scratch volume |
| Farm access | Local node only | Tractor farm with shared storage |
​
## Recipes

### Recipe 1: Point Tractor at a shared texture library

Set the render node to resolve texture paths from the studio library instead of local disk.

1. Open **Edit > Preferences > Path Substitution**.
2. Add a mapping from the show root (e.g. `/show/foo/tex`) to the Windows UNC path (`\\fileserver\show\foo\tex`).
3. Enable **Resolve on Read** and click **Apply**.
4. Reload the scene and check the log for unresolved asset warnings.

**Gotcha:** Mappings are case-sensitive on the render farm even though Windows paths are not, so match the show root exactly.

### Recipe 2: Bake a global illumination cache for a shot

Precompute indirect lighting so per-frame renders finish inside the farm window.

1. Load the shot and open **Render > Global Illumination > Bake Cache**.
2. Set the cache resolution to match your final frame size and confirm the bounce count.
3. Choose an output path on the shared scratch volume and start the bake.
4. Attach the resulting `.gic` cache file to the shot in the **Render Settings** panel.

**Gotcha:** A cache baked with a different camera crop will not match, so rebake after any framing change.

### Recipe 3: Tune ray-traced subsurface scattering on skin

Get believable light bleed through skin without blowing the render budget.

1. Select the skin material and open the **Subsurface** tab.
2. Set the scattering radius in millimeters to match the character scale, not scene units.
3. Lower **Ray Depth** to 3 and raise **Sample Count** until noise clears in a test crop.
4. Render a single frame region and compare against the reference plate.

**Gotcha:** Radius values copied from a meter-scale scene will look waxy on a centimeter-scale asset, so rescale the material.

### Recipe 4: Submit a frame range to the Tractor farm

Send a chunked render job to the farm without blocking your workstation.
​
1. Open **File > Submit to Farm** and pick the render profile for the show.
2. Set the frame range and chunk size, then choose the priority queue.
3. Assign the job to the correct blade pool and click **Submit**.
4. Watch progress in the **Tractor Dashboard** and reopen failed chunks from there.

**Gotcha:** Chunk sizes larger than the blade's VRAM can spill to system RAM and stall, so keep chunks at 1 to 4 frames.

### Recipe 5: Diagnose a black frame from a farm render

Track down a frame that rendered empty while neighbors came out fine.
​
1. Pull the job's log from the **Tractor Dashboard** and check for missing asset errors.
2. Verify the frame's assigned blade has the same path substitutions as your workstation.
3. Re-render the single frame locally with **Render > Current Frame** to isolate farm versus scene issues.
4. If local render is clean, resubmit the chunk with the blade pool pinned to a known-good node.

**Gotcha:** A blade with a stale environment file can silently fall back to default paths, so check the node's env version first.

### Recipe 6: Export a deep EXR for compositing

Deliver a render with deep samples so the compositor can refocus and regrade.

1. In **Render Settings > Output**, set the format to **OpenEXR (deep)**.
2. Enable **Deep Alpha** and choose the sample depth your comp pipeline expects.
3. Set the output path and confirm the file naming tokens.
4. Render a test frame and open it in your compositor to verify sample counts.

**Gotcha:** Deep EXR files grow fast; a full frame range at high sample depth can fill a scratch volume overnight.

## FAQ

### How do I match Tractor's color output to the studio display transform?

Set the show's color config in **Edit > Preferences > Color Management** and point it at the same OCIO config the farm blades use. A mismatch shows up as a gamma shift between local previews and farm frames.

### Can I run Tractor on a laptop for look development?

Only for lightweight lookdev. Laptop GPUs below the VRAM floor will fail to load large scenes, and ray-traced subsurface passes will fall back or error out.

### Why does my GI cache fail to attach after a scene relink?

Relinking a scene rewrites asset IDs, and the cache is keyed to the old IDs. Rebake after relinking or attach the cache before relinking assets.

### How do I add a new blade to an existing Tractor farm?

Register the machine with the farm's blade manager, install the matching Tractor build, and confirm the shared storage mounts at the same drive letters as the other blades.

## Notes

Pixar Tractor is a product of Pixar Animation Studios. Windows, OpenEXR, and OpenGL are referenced for compatibility only. Feature availability and system behavior depend on the Tractor build and studio pipeline configuration.

<!-- m:2dfb58c9ea -->

