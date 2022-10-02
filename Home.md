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
GrabCut mask values:
* `.BGD` -- Background
* `.FGD` -- Foreground
* `.PR_BGD` -- Probable Background
* `.PR_FGD` -- Probable Foreground
### `PYR`
Scale factor for reduction in `cast.segment` and `cast.palette`.
### `batch`
Count of complete invocations of `cast.init`.
### `delete` (mat)
Overwrite mat and resize to 1, to release memory.
### `mask` -- div#mask
Contains batch output with: feature masks, kmeans counts, color pickers.
### `orient` (file) -- [loadImage](https://blueimp.github.io/JavaScript-Load-Image/)
Orient and resize image file input.
### `resize` (obj, prc, centered): obj
Resize a Mat or Rect.
### `roi`
Canvas#roi provides visual feedback to user of OpenCV feature mask ROI.
### `src`
Canvas#chromaImg from `sto.orient` is the provided image.
### `swatch` 
A feature ROI in `cast.palette`, such as `.bump`, `.bg`, `.eye`, `.hair`, `.iris`, `.lips`, `.skin`.
Prefix (ex: `f0`) is index of face feature detected
* 
  * { `count`, `depth`, `face`, `kmeans`, `mat`, `to` }
### `update` (complete, loading): complete
The origin of value `complete` determines progress: 
* `cast.orient`: call `cast.init` 
* `cast.segment` and `cast.palette`: update UI progress from `sto.updated`
* Abort/Complete: call `cast.composite`, `Pixi`, `chart`
### `updated`
Named setTimeout reference from `sto.update`.
### `var`: 
* `.bmp` -- Mat for depth of `PIXI.filters.DisplacementFilter`
* `.dst` -- Mat for `cast.composite` (copy of src)
* `.hsv` -- Mat for `cast.diff` and `cast.pyramid`
* `.src` -- Mat from `cast.init` from #chromaImg (responsive)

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