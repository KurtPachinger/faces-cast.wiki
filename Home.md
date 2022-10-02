Welcome to the faces-cast wiki!

## Overview
Users may provide a photo which is then oriented from EXIF. Faces are detected (cascade) and ROI masks are colorized (kmeans, grabcut).

### Presets
* Set quality slider for speed or resolution.
* Set default colors for region or id.

### Displays
* Hover src (onionskin) to view ROI, colorization, & depth(s).
* Hover dst (recolored composite) to interact with depth map.

### ROI Layer Masks
* Set slider to magnify details.
* Hover to view mask GrabCut refinements.
* Click to set mask colorization.
* Hover to highlight mask palette in color wheel.

### Color Wheel (HSV)
* Plot ROI relative sample size from kmeans.

# Program

## `sto`
### `GC`
GrabCut values
* `.BGD` -- Background
* `.FGD` -- Foreground
* `.PR_BGD` -- Probable Background
* `.PR_FGD` -- Probable Foreground
### `PYR` -- scale factor
### `batch` -- count of complete invocations
### `delete` (mat)
### `mask` -- div#mask
### `orient` (file)
### `resize` (obj, prc, centered)
### `roi` -- Canvas#roi
### `src` -- Canvas#chromaImg
### `swatch` 
Prefix (ex: `f0`) is index of face feature detected
* `.bump`, `.bg`, `.eye`, `.hair`, `.iris`, `.lips`, `.skin`
  * { `count`, `depth`, `face`, `kmeans`, `mat`, `to` }
### `update` (complete, loading)
### `updated`
### `var`: 
* `.bmp` -- Mat 
* `.dst` -- Mat 
* `.hsv` -- Mat 
* `.src` -- Mat 

## `cast`
### `absdiff` (arr)
### `composite` (complete)
### `diff` (rect, face)
### `init` ()
### `layer` (idx, name, mat)
### `palette` (rect, lim)
### `pyramid` (rect)
### `recolor` (mat, mask, col)
### `roi_ui` (rect, color)
### `segment` (face)