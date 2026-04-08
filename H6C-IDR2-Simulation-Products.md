The simulations used in [First Results from HERA Phase II](https://arxiv.org/abs/2511.21289) are described here, along with how you can access them.

# Simulation Description

The simulations were run with the scripts in [validation-sim](https://github.com/hera-team/validation-sim). 
The simulations have the following components:

- Sky Models:
  - 21cm: power-law power spectrum computed with `redshifted_gaussian_fields`, HEALpix with `Nside = 1024`
  - Diffuse: GSM08 via `pygdsm`, HEALpix with `Nside=1024`
  - Point Source: A-Team from GLEAM + uniformly distributed sources with flux density distribution from Franzen+2019, down to flux density at which the expected number of sources is `12*1024^2` (i.e. the same number of sources as pixels in the diffuse map).
- Beam: HERA Vivaldi Beam from Fagnoni+21, the same for all antennas
- All 350 antennas, using actual positions (not idealized onto redundant grid). *However* only one visibility per redundant group was simulated for the ideal simulations (using the baseline vector of the first baseline in the group).

# Simulation Product Locations

All simulation products can be found in 

```/lustre/aoc/projects/hera/Validation/DataReleases/H6C-IDR2/```

Note however that this directory is merely a symlink to cold storage. If you would like to work with the files extensively on NRAO, staging them back onto `lustre` is recommended. For the remainder of this document, this directory will be called `$BASE`.

## Sky Models

All sky models are stored in ```$BASE/sky_models/```.

In this folder are `Canonical/` models, which are the sky models that were actually used for the final simulations that were run through the full validation pipeline, as well as `Extra/` models that were run for debugging and exploration. Furthermore, there is a `raw/` directory that contains raw input files that were used to make the full sky models (e.g. the list of A-team sources). 

## Ideal Simulations

The "ideal" simulations, which are computed without noise or other instrumental systematics (only the beam) over a full 24 hours of LST at ~5 second resolution, are stored in:

```$BASE/chunked-ideal-sims```.

> [!NOTE]
> The simulation scripts (in `validation-sim`) produce data files that include many LSTs and one frequency channel. We then cornerturn
> these files, obtaining files with a small number of LSTs, and all channels. The `chunked-ideal-sims/` contains this latter product.

## Systematics-Corrupted Data

Mock data that includes combinations of sky models as well as noise and mutual coupling can be found in:

```$BASE/sim_data/```.

In here there are a few products:

- `diffuse/`
- `ptsrc/`
- `foregrounds/` (sum of `diffuse + ptsrc`)
- `eor`
- `sum` (sum of `foregrounds + eor`). 

## LST-Binned "processed" data

We don't store the nightly mock data, but we did keep the LST-binned products, in 

```$STORE/lstbin-outputs/v3.1-simultaneous-inpaint/inpaint/zen.LST.<JD>.000.sum.uvh5```

This data has been processed through the HERA analysis pipeline, and has the same format as described in the [H6C IDR2 docs](https://github.com/HERA-Team/H6C-IDR2?tab=readme-ov-file#lst-binned-data).

If you prefer to look at only a few baselines, but a wide range of times, that data can be found in 

```$BASE/lstbin-outputs/v3.1-simultaneous-inpaint/inpaint/single-baseline-files/zen.LST.baseline.*.sum.uvh5```


## Single-baseline power spectra

These are stored in 

```$BASE/lstbin-outputs/v3.1-simultaneous-inpaint/inpaint/single_baseline_files/zen.LST.baseline.*.sum.pspec.h5```

