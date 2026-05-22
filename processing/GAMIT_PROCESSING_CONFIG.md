# GAMIT/GLOBK Processing Configuration

This document covers processing-time configuration choices that live outside the install procedure: which reference frame to use, how to handle higher-order ionosphere corrections, and how to set up atmospheric pressure loading grids. These apply once GAMIT/GLOBK is installed and you start running actual processing, and are independent of the OS the install ran on.

For the install procedure itself, see [INSTALL_UBUNTU2404.md](INSTALL_UBUNTU2404.md) (or the equivalent doc for your OS).

## Contents

1. [ITRF2020 Reference Frame](#itrf2020-reference-frame)
2. [Higher-Order Ionosphere Corrections](#higher-order-ionosphere-corrections)
3. [Atmospheric Pressure Loading Grids](#atmospheric-pressure-loading-grids)

## ITRF2020 Reference Frame

ITRF2020 is the current reference frame and should be used from the start. Unlike previous realizations, ITRF2020 includes seasonal signals as periodic terms, provided relative to both the Earth's center of mass and center of figure. An official geocenter motion model is available to convert between the two (https://itrf.ign.fr/ftp/pub/itrf/itrf2020/ITRF2020-geocenter-motion.dat).

Two a priori coordinate files should be available in `~/gg/tables/`:

- `itrf20m.apr` — center-of-mass reference frame
- `itrf20f.apr` — center-of-figure reference frame

These will eventually replace the default `~/gg/tables/lfile.apr`.

**Choosing between center of mass and center of figure matters**, since their relative motion is almost entirely seasonal. This affects interpretation of time series, particularly when studying seasonal signals.

To remove the periodic terms from the a priori coordinates, append `-PER` to the filename in the GLOBK/GLORG command file:

```
apr_file itrf20m.apr-PER
```

## Higher-Order Ionosphere Corrections

GAMIT 10.71 defaults to using higher-order ionosphere corrections via IONEX files. The setup depends on whether you are doing final or rapid processing.

**Final processing** (recommended default):

- Set `Ion model = GMAP` in `sestbl`
- `sh_gamit` will implicitly use `-ion igsg` (final IGS IONEX product), just as it implicitly uses `-orbit igsf` for final orbits

**Rapid processing** (within a few days of the current date):

- Set `Ion model = NONE` in `sestbl`
- Pass `-ion igrg` explicitly to `sh_gamit` to use the rapid IGS IONEX product

## Atmospheric Pressure Loading Grids

Download VMF APL grids from https://vmf.geo.tuwien.ac.at/APL_products/GRID/ (`vmfaplnt_cm.YYYY` files, ~543 MB/year). These come from the same source as the VMF tropospheric grids already in the processing pipeline.

Enable in `sestbl`:

```
Apply atm loading = Y
Use atml.grid = Y
```

**Important:** Atmospheric loading corrections must be applied consistently across all campaigns and all years from the start. Do not mix corrected and uncorrected epochs in the same GLOBK time series.

For automatic daily updates, add the APL grids to the `update_vmf_grids` script. When reprocessing historical data, download grids for all years being processed before starting.
