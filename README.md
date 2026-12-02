# What's Inside? An Animated CT Slice Library

**Live site:** https://tarunmalepati99.github.io/ct-library/ &nbsp;Â·&nbsp; **Slideshow:** https://tarunmalepati99.github.io/ct-library/slideshow.html

An animated library of 20 real CT / X-ray scans from the Open SciVis Datasets. Every scan spins,
peels away its outer layers, is cut open, and is sliced through from the top, front and side.
8 scans also come **colored by density**, so each material (bone, enamel, metal, plastic...) has its own color.
Click any scan for the full-screen viewer (all animations, color/grayscale, play/pause, scrubbing, speed).

## How it was made
- **Data:** Open SciVis Datasets (Pavol Klacansky, SCI Institute, University of Utah), official voxel spacing per scan.
- **Rendering:** ParaView 6 (`pvpython`, offscreen) on IU Research Desktop, 2560x1440 frames.
  Slice sweeps use single-slice extracts; 3D views use GPU volume rendering with an automatic opacity
  ramp (Otsu threshold on each scan's histogram).
- **Color versions:** false color. A CT scan stores one value per voxel (how strongly it blocked X-rays, roughly density),
  so colors are assigned to hand-picked density ranges read off each scan's histogram. Materials with the same density
  get the same color; labels such as "plastics" vs "metal" mean lower vs higher density.
- **Video:** H.264, 1080p on this site (1440p masters for the big-screen version).

## Files
- `index.html` gallery + viewer, `slideshow.html` stand-by screen (`?only=color` shows only the color versions)
- `entries/<scan>/` videos, stills and `meta.json` (render settings) per scan

Data: Open SciVis Datasets, Pavol Klacansky (SCI Institute, University of Utah); original contributors credited per dataset. Visualizations rendered in ParaView by Tarun Malepati, Scientific Visualization, Fall 2026, Indiana University. Colors are false color mapped by density, with ranges and labels chosen by hand from each scan's histogram.
