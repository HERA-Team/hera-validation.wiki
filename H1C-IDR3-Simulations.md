# Overview

The data for the H1C IDR3 sims reported in [HERA+2023)](https://ui.adsabs.harvard.edu/abs/2023ApJ...945..124H/abstract) are available upon 
reasonable request.  For collaboration members, the paths on the NRAO machines are listed below.

There are three main versions of the simulated data, for different levels of processing:

1. Daily raw visibilities (equivalent to raw HERA observations in terms of format/content)
2. Daily "processed" visibilities (processed by some portion of the analysis pipeline)
3. LST-binned data suitable for power spectrum analysis.

# Properties of the Simulations

The simulated data has the following properties (see above linked paper for details):

* EoR is a Gaussian Random Field with power-law power spectrum
* Foregrounds are GLEAM + eGSM
* 10 full days were simulated (nominally 245 + [8098, 8099, 8101, 8102, 8103, 8106, 8107, 8108, 8110, 8111])
* Visibility Simulator was `matvis`
* Primary Beam was Fagnoni+2019 HERA beam model
* Simulations consist of all H1C IDR3 antennas / baselines used in analysis
* Frequency range/resolution is the same as H1C data (i.e. 100-200 MHz in 1024 channels)
* Systematics applied to the data (where appropriate) are:
  * Thermal Noise: based on constant receiver noise plus simulated autos
  * Bandpass Gains: randomly perturbed around H1C bandpass measurements
  * Cable Reflections
  * Cross-coupling


# Where to find the files

All the simulation outputs are kept on cold storage at NRAO, at this path:

```
/lustre/aoc/projects/hera/Validation/DataReleases/H1C-IDR3/
```

Through the rest of this page we will refer to this as `$BASE` for brevity.

## Ideal Simulations

Per-channel files exist in 

```
$BASE/nightly-processing/raw_data/<SKY_MODEL>/
```

where `<SKY_MODEL>` is one of `diffuse`, `eor` and `ptsrc`.

Corner-turned "chunked" files (all frequencies, few times) are in 

```
$BASE/nightly-processing/chunked_data/<SKY_MODEL>/
```

## Systematics-Corrupted Visibilities

These are in 

```
$BASE/nightly-processing/corrupted_data/<SKY_MODEL>/
```


As far as I can tell, we did not keep the nightly-processed (i.e. calibrated and LST-binned) datasets.
## Daily Raw Visibilities

These reside in 

```$BASE/test-4.0.0/data/visibilities/245*/``` 

There is one subfolder for each "day" of mock observations.

The files in each of these directories follow this naming convention: `zen.{jd_major}.{jd_minor}.{sky_component}.{state}.uvh5`.  
The `{sky_component}` indicates which sky models are present in the data, and can be one of

* `eor`: The EoR.
* `foregrounds`: The Foregrounds (both GLEAM and eGSM)
* `sum`: Both EoR and Foregrounds

The `{state}` indicates whether the state of the data in terms of systematics, and can be one of

* `true`: No systematics included (including noise)
* `corrupt`: All systematics included (see above list)
* `uncal`: only bandpass gains included.

For example, the command `ls zen.2458098.32685.*` yields:

```
zen.2458098.32685.eor.true.uvh5
zen.2458098.32685.foregrounds.corrupt.uvh5
zen.2458098.32685.foregrounds.true.uvh5
zen.2458098.32685.sum.corrupt.uvh5
zen.2458098.32685.sum.true.uvh5
zen.2458098.32685.sum.uncal.ref_uncal.uvh5
zen.2458098.32685.sum.uncal.uvh5
```

## Daily Processed Visibilities

The partially-processed visibilities are in 

```$STORAGE/test-4.0.0/pipeline/245{jd}_{kind}/```

where `{kind}` represents which data was input to the processing, and can be one of

* `foregrounds`: Just foregrounds (no EoR) with all systematics
* `sum`: FG+EoR with all systematics
* `sum_uncal`: FG+EoR with just bandpass gains but not other systematics

Other combinations of mock observations (eg. `eor.corrupt`) were not processed.

Each of these folders contains a number of files. Each file corresponds to a stage/product
of processing, such as firstcal, abscal, smoothcal etc. For example, the files in 

```$STORAGE/test-4.0.0/pipeline/2458098_foregrounds/``` 

are:

```
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.abs.calfits
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.autos.uvh5
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.first.calfits
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.firstcal_metrics.hdf5
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.flagged_abs.calfits
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.flagged_abs_vis.uvh5
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.noise_std.uvh5
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.omni.calfits
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.omni_vis.uvh5
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.smooth_abs.calfits
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.smooth_abs_vis.uvh5
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.uvh5
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.calibrated.ms
2458098_foregrounds/zen.2458098.49089.foregrounds.corrupt.calibrated.uvh5_image
```

The fully-processed files end with `.smooth_abs_vis.uvh5`.

## LST-Binned Data

The final LST-binned data suitable for power spectrum analysis is in 

```$STORAGE/test-4.0.0/pipeline/LSTBIN/```.  

Within this directory, the LST-binned data for different combinations
of input models and processing is kept in different directories, namely:

* `sum/`: FG+EoR, systematics applied, then calibrated out. 
* `foregrounds/`: FG-only (no EoR), systematics appplied, then calibrated out.
* `true_eor/`: EoR-only, no systematics applied
* `true_foregrounds/`: FG-only, no systematics applied
* `true_sum/`: FG+EoR, no systematics applied

In particular, no EoR-only with systematics was produced.

In each directory there are a great number of files. The most important files (i.e the LST-binned
and pre-processed visibilities) have the filename convention `zen.grp1.of1.LST.{lst}.HH.{processing_tags}.uvh5`.
Here the `lst` is a floating point number giving the LST in radians. The `{processing_tags}` are 
a group of single upper-case characters that indicate which processing steps have been applied. They are:

* O: omnical
* C: abscal
* R: RFI
* S: smoothcal
* L: LST binned
* P: in-painted
* X: cross-talk mitigated
* T: time averaged
* K: pseudo-Stokes

For example, doing `ls LSTBIN/foregrounds/zen.grp1.of1.LST.*.HH.O*.uvh5` gives

```
LSTBIN/foregrounds/zen.grp1.of1.LST.0.28190.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.03362.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.28190.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.03441.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.28268.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.12759.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.28973.HH.OCRSLPXTK.uvh5  LSTBIN/foregrounds/zen.grp1.of1.LST.1.12759.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.28973.HH.OCRSLPXT.uvh5   LSTBIN/foregrounds/zen.grp1.of1.LST.1.12837.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.37586.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.22156.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.37586.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.22156.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.37665.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.22234.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.46983.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.22939.HH.OCRSLPXTK.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.46983.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.22939.HH.OCRSLPXT.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.47061.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.31552.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.56380.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.31552.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.56380.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.31631.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.56458.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.40949.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.60295.HH.OCRSLPXTK.uvh5  LSTBIN/foregrounds/zen.grp1.of1.LST.1.40949.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.60295.HH.OCRSLPXT.uvh5   LSTBIN/foregrounds/zen.grp1.of1.LST.1.41027.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.65776.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.50345.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.65776.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.50345.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.65854.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.50424.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.75173.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.54261.HH.OCRSLPXTK.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.75173.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.54261.HH.OCRSLPXT.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.75251.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.59742.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.84569.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.59742.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.84569.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.59820.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.84648.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.69139.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.91617.HH.OCRSLPXTK.uvh5  LSTBIN/foregrounds/zen.grp1.of1.LST.1.69139.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.91617.HH.OCRSLPXT.uvh5   LSTBIN/foregrounds/zen.grp1.of1.LST.1.69217.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.93966.HH.OCRSLP.uvh5     LSTBIN/foregrounds/zen.grp1.of1.LST.1.78535.HH.OCRSLP.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.93966.HH.OCRSL.uvh5      LSTBIN/foregrounds/zen.grp1.of1.LST.1.78535.HH.OCRSL.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.0.94044.HH.OCRSLPX.uvh5    LSTBIN/foregrounds/zen.grp1.of1.LST.1.78613.HH.OCRSLPX.uvh5
LSTBIN/foregrounds/zen.grp1.of1.LST.1.03362.HH.OCRSLP.uvh5
```
