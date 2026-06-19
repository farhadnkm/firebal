# FIREBAL

**GPU-accelerated 3D deconvolution, accessible through a browser — no local CUDA setup required.**

[![DOI](https://img.shields.io/badge/DOI-10.6084%2Fm9.figshare.32667330-blue)](https://doi.org/10.6084/m9.figshare.32667330)

This repository accompanies our manuscript and provides the example datasets used to
generate the figures, together with a quick-start tutorial for the FIREBAL web
application.

---

## Contents

| | |
|---|---|
| **Supporting data** | Hosted on Figshare — see [Dataset](#dataset) below |
| **This README** | Tutorial for submitting and retrieving deconvolution jobs through the FIREBAL web app |

---

## Dataset

The datasets used to produce the figures in the manuscript are available on Figshare:

📦 **<https://figshare.com/articles/dataset/FIREBAL_Supporting_Data/32667330>**

If you use this dataset, please cite it as:

> *[Manuscript citation — to be added]*
>
> Supporting dataset: doi:[10.6084/m9.figshare.32667330](https://doi.org/10.6084/m9.figshare.32667330)

---

## Web App Tutorial

The FIREBAL web app runs the full GPU deconvolution pipeline on a remote server —
upload a TIFF, configure a few parameters, and download the deconvolved result.
Jobs are processed in a queue, so you're free to close the tab and come back later.

**App URL:** `[ADD PUBLIC WEB APP URL HERE]`

The interface is organized into five tabs: **Files → PSF → Algorithm → Output → Job
Detail**. Work through them top to bottom, then submit.

### 1 · Files

| Field | What it does |
|---|---|
| **Image TIFF** | Click or drag-and-drop your image stack. Accepts `.tif` / `.tiff`. |
| **PSF TIFF** *(optional)* | Provide a measured PSF directly. Leave empty to generate one server-side on the **PSF** tab. |
| **Axis order** | The dimension order of your TIFF (fastest axis last). Default `TZCYX` matches Fiji's hyperstack convention. |
| **Channels** | Process all channels, or a single channel by index. |
| **Timepoints** | Process all timepoints, or a single timepoint by index. |
| **Number of channels** | Set this to build a per-channel optical-parameter table on the PSF tab (e.g. different emission wavelengths per channel). |

**Axis-order auto-detection.** If you leave **Axis order** at its default `TZCYX`,
the server infers the correct order from the number of dimensions in your file:

| Input dimensionality | Assumed order |
|:---:|:---:|
| 2-D | `YX` |
| 3-D | `ZYX` |
| 4-D | `CZYX` |
| 5-D | `TZCYX` |

If your data uses a non-standard order (e.g. `ZCYX`), enter it explicitly.

### 2 · PSF

Skip this tab entirely if you uploaded a PSF file. Otherwise, the server generates
a theoretical PSF from your optical parameters — and automatically sizes the PSF
grid to match the processing tile, so there's nothing to configure there.

| Field | Notes |
|---|---|
| **Modality** | `Widefield` or `Confocal`. |
| **Voxel size (dZ / dY / dX)** | In µm — should match your image's physical sampling. |
| **Aperture size** *(confocal only)* | Pinhole size in µm. |
| **Approx. excitation with emission PSF** *(confocal only)* | Check to skip a separate excitation-PSF calculation. Uncheck to specify an excitation wavelength explicitly. |
| **Emission wavelength, NA, refractive index** | Standard objective/immersion parameters. |
| **Spherical aberration** | Z(4,0) Zernike coefficient, for refractive-index-mismatch correction. |
| **Presets** | One-click common fluorophores (DAPI, GFP, FITC, mCherry, Cy5/647). |

### 3 · Algorithm

| Field | Default | Description |
|---|:---:|---|
| **Use tiled processing** | off | Enable for volumes too large to fit in GPU memory at once. |
| **Margin (Z / Y / X)** | 16 | Overlap between neighbouring tiles, blended at tile boundaries. Only shown when tiling is enabled. |
| **Poisson pad (Z / Y / X)** | 8 | Padding added around each tile/volume to suppress edge ringing. |
| **Iterations** | 2 | Number of Richardson–Lucy iterations. |
| **Wiener param Δ** | 1e-4 | Back-projector regularization strength. |
| **OTF threshold** | 1e-6 | Frequency-domain rational-mask cutoff. |
| **Background α** | 0.1 | Floor added after each iteration. |
| **Wiener adapt γ** | 0.0 | Iteration-dependent Wiener adaptation rate (`0` = fixed back-projector). |
| **Upsample factor** | 1.0 | Lateral (XY) super-resolution zoom. `1.0` = output matches input size; `2.0` = double resolution in X/Y. Axial (Z) sampling is unaffected. |

> If your volume exceeds available GPU memory, the server automatically retries
> with a smaller tile size rather than failing outright.

### 4 · Output

| Field | Notes |
|---|---|
| **Filename** | Leave blank to auto-name the result from the input filename. |
| **Bit depth** | `uint16` (min–max scaled, 0–65535), `uint8` (0–255), or `float32` (raw, unscaled). |

The result is written as a Fiji-compatible `TZCYX` hyperstack, with the voxel size
taken from the PSF voxel-size settings on the PSF tab.

### 5 · Submit & monitor

Click **▶ Submit job**. Your job appears in the **Queue** panel on the left with a
live progress bar; click its card (or the **Job Detail** tab) to follow the
processing log in real time. Once the status reads `done`, a **⬇ Download result**
button appears — both in the queue card and in the Job Detail view.

---

## Tips for best results

- **Even tile and PSF dimensions are preferred.** The default auto-tiling already
  selects even sizes; if you set tile dimensions manually, even numbers avoid a
  one-voxel boundary asymmetry.
- **Match your PSF voxel size to your image voxel size.** A mismatch will bias the
  effective resolution of the deconvolved result.
- **Start with a small iteration count** (the default of 2–10) and increase only if
  the result is still visibly under-deconvolved — too many RL iterations amplifies
  noise.

---

## License & Citation

This repository is released under `[ADD LICENSE HERE — e.g. MIT / CC-BY-4.0]`.

If you use FIREBAL or the accompanying dataset in your work, please cite the
manuscript and dataset as described in [Dataset](#dataset) above.

## Contact

`[ADD CONTACT EMAIL / GITHUB ISSUES LINK HERE]`
