# Idealized magnetic core projections

[The idealized catalogue](idealized/catalogue.csv) lists **41,520 observations**
of **1,038 exported MHD core cubes**.
Each row identifies one full map at one line of sight (LOS) and one Gaussian
beam FWHM. All 40 rows for a cube share the same 3D measurements.

[Data preview](#data-preview) · [Load the example](#load-the-example) · [Maps and masks](#maps-and-masks) · [Catalogue conventions](#catalogue-conventions)

The 1,038 core cubes used to generate this dataset of synthetic observations
come from the following MHD simulation datasets:

- YUAN, Shibo (2026). [1234-corecubes](https://doi.org/10.48668/SRPCP7).
  CUHK Research Data Repository, V1.
- YUAN, Shibo (2026). [2890-corecubes](https://doi.org/10.48668/6H18FL).
  CUHK Research Data Repository, V1.
- YUAN, Shibo (2026). [1729-corecubes](https://doi.org/10.48668/DIJUE7).
  CUHK Research Data Repository, V1.
- YUAN, Shibo (2026). [7028-corecubes](https://doi.org/10.48668/OPNK0T).
  CUHK Research Data Repository, V1.

## Data preview

The preview shows `seed1729_core_snap046id001` at 0.920 Myr, viewed along
`n04` with an 8″ beam. The brightest ridge marks the highest column density.

| Full 3D cube | Enclosed mass | Mean field strength | Field angle dispersion | Velocity dispersion |
|---|---:|---:|---:|---:|
| Snapshot 046 | 33.29 M☉ | 18.38 µG | 36.47° | 0.632 km/s |

![Six maps at the top left, ten viewing directions at the bottom left and four beam widths on the right.](preview/combined-preview.png)

- **Top left:** The six arrays in storage order: intensity, Stokes Q,
  Stokes U, column density with three aperture outlines, LOS velocity
  centroid and LOS velocity dispersion.
- **Bottom left:** Ten column density projections at 8 arcseconds, from
  `n00` to `n09`. The narrow ridge in `n04` appears much broader in `n07`.
- **Right:** The same 0.31 pc region at 8, 12, 16 and 20 arcseconds. Peak
  column densities are 451, 398, 351 and 313 solar masses per square parsec.


## Load the example

Run this from `public_data/` to open the six maps and masks shown above.
The [example archive](idealized/1729/seed1729_core_snap046id001.tar.gz)
contains all 40 views of this core. The four simulation directories under
`idealized/` are `1234`, `1729`, `2890` and `7028`.

Core IDs are local to each snapshot; they do not establish a time series.

`core_name` is the archive filename without `.tar.gz` and includes the seed
to avoid collisions. `archive_path` is relative to `idealized/`;
`member_path` is the exact name in the tar archive.

```python
import csv, io, tarfile
from pathlib import Path
import numpy as np

root = Path("idealized")
with (root / "catalogue.csv").open(newline="", encoding="utf-8") as f:
    row = next(r for r in csv.DictReader(f)
               if r["core_name"] == "seed1729_core_snap046id001"
               and r["los_id"] == "n04" and float(r["beam_fwhm_arcsec"]) == 8)
with tarfile.open(root / row["archive_path"], "r:gz") as tar:
    data = tar.extractfile(row["member_path"]).read()
with np.load(io.BytesIO(data), allow_pickle=False) as z:
    I, Q, U, Sigma, centroid, linewidth = z["maps"]
    pol_valid = z["pol_valid"]
    regions = {k: z[k] for k in ("small", "medium", "large") if k in z}

print(Sigma.shape, sorted(regions), round(float(Sigma.max()), 1))
# (456, 456) ['large', 'medium', 'small'] 450.8
```

## Maps and masks

### Map layout

Each archive contains 40 NPZ files, covering `n00` through `n09` at each of
the four beam widths: `b08`, `b12`, `b16` and `b20` (arcseconds). The `maps`
array is float32 with shape `(6, pixels, pixels)`.

Increasing row and column indices point along the CSV's `north` and `east`
unit vectors, respectively. All vectors use the simulation's Cartesian
x, y and z coordinates. LOS velocities are positive along the listed unit
vector.

Maps retain the entire detector field, including beam padding. The distance
is 400 pc and pixels are 2 arcseconds across.

| Index | Map | Units |
|---:|---|---|
| 0 | I, ideal intensity | solar masses per pc² |
| 1 | Q, linear Stokes | solar masses per pc² |
| 2 | U, linear Stokes | solar masses per pc² |
| 3 | Sigma, mass column density | solar masses per pc² |
| 4 | LOS velocity centroid | km/s |
| 5 | LOS velocity dispersion (standard deviation) | km/s |

### Map conventions

I and Sigma coincide for this emissivity. Stokes Q and U describe the
polarization electric vector, which is perpendicular to the projected
magnetic field. They encode orientation without inclination suppression.

These maps do not include radiative transfer, thermal broadening,
instrumental noise or velocity-channel data. Use positive Sigma for velocity
statistics.

### Masks

`pol_valid` is a Boolean polarization validity mask. To compute a
polarization angle, also require nonzero polarized intensity.

`small`, `medium` and `large` are optional Boolean connected contours around
the peak of the beam-specific column map, targeting 10–20%, 30–45% and
60–80% of the projected geometric area.

`has_small`, `has_medium` and `has_large` flag the available keys (1 or 0).
Unavailable contours are omitted. The maps are uncropped; none of these
masks is a full-domain geometric footprint.

## Catalogue conventions

### Time and cube measurements

- `time_myr` is elapsed time from snapshot 000: `snapshot × 0.020 Myr`.
- Enclosed mass, volume and mean volume density use all valid cells in
  the full exported 3D cube, including material outside the original
  extraction mask. The density is mass divided by volume. These quantities
  do not refer to the individual projected contours.

### Magnetic field

- `B_mean_direction_{x,y,z}` is the unit vector along the signed volume
  mean magnetic field. `B_mean_{x,y,z}_uG` stores the components in µG.
  `B_mean_strength_3d_uG` is the volume mean of the individual magnitudes;
  `B_mean_vector_norm_uG` is the magnitude of the mean vector.
- `B_angle_dispersion_3d_deg` is the volume-weighted RMS of the acute
  angles from the principal magnetic axis, in degrees. For unit field
  directions u, the axis is the principal eigenvector of the mean of
  u uᵀ. Reversals leave this axial dispersion unchanged. The catalogue
  reports the fraction of cells with defined directions and the difference
  between the two largest eigenvalues (`B_axis_gap`; values below 0.05
  indicate that the axis is weakly constrained).

### Velocity

`V_mean_{x,y,z}_kms` is the mass-weighted center-of-mass velocity in the
simulation frame. `V_mean_speed_3d_kms` is the mass-weighted average of
the 3D speeds; `V_mean_vector_norm_kms` is the magnitude of the mean
velocity. `V_dispersion_3d_kms` is the square root of the mass-weighted
mean squared 3D speed relative to the center of mass.

The `V_volume_*` columns provide the corresponding volume-weighted
components, mean speed and dispersion. Dispersion includes shear, rotation
and infall.

### Export conventions

The native exports use the ZEUS magnetic conversion of 14.4/5.044 µG per
stored unit and the project velocity conversion from pc/Myr to km/s.
The calculations treat the exported vector components as co-located;
their underlying solver centering has not been independently certified.
