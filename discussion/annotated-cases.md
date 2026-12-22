# Annotated cases

This document applies the proposal [Light curve annotation](../proposal/light-curve-annotation.md) to every light curve
we use as evidence: the cases of [coupling-group.md](coupling-group.md), §1, ATLAS forced photometry, SDSS Stripe
82, and unTimely. It checks whether the proposal fits all of them, and lists what remains open. The proposal itself shows only a few
of these annotations (its section 5).

**"The Note"** is the IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1 (Nebot et al.; dated
2020-05-05 on its title page, published 2023-11-22, <https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/>).
**"The proposal"** is the document linked above. Other abbreviations are explained in the
[README](../README.md#terms-used-in-these-documents).

How to read the annotations:

- Column names, units and descriptions are those of the files in [evidence/](../evidence/README.md); the source of each
  file is given there. Nothing here is taken from our own services.
- `measure`, `PHOTCAL` and the `TIMEPIXR` group are written as in the proposal (sections 3.2–3.4). Where a group is
  the same as in the proposal's examples, its `PARAM`s are abbreviated with `…`.
- A value that the file does not state is not filled in. The annotation then marks it as a comment, `<!-- not stated
  in the file: … -->`; a provider would have to give it.
- Judgements of ours, where the file leaves a choice, are marked **[ours]**.
- "Open issue *n*" refers to the proposal, section 6.

The cases are ordered as in the coupling note, with ATLAS after TESS.

## 1. Gaia DR4 epoch photometry

[Evidence](../evidence/esa_gaia_dr4_epoch_1936512041221649536_20261208.xml). Three bands in one table, each with its
own time (`g_obs_time` "Transit averaged G band observing time", `bp_obs_time`, `rp_obs_time` "BP/RP CCD transit
observing time"), flux in electrons per second, its error, its signal-to-noise ratio and its magnitude. ESA's three
`PHOTCAL` groups list these columns by `FIELDref`.

Calibration. Each band gets the three groups of the proposal's example 5.1: one for the magnitude (ESA's group, with
the flux UCD for the zero point), a `Pogson` group for the flux in electrons per second, and a `LinearFlux` group from
electrons per second to Jy. The constants:

| Band | `filterIdentifier` (ESA) | zero-point flux, Jy (ESA) | zero point, mag of 1 e⁻/s | linear reference value, e⁻/s |
| --- | --- | --- | --- | --- |
| G | `GAIA/GAIA4.G` | 3328.164 | 25.6237 | 1.77615 × 10^10 |
| BP | `GAIA/GAIA4.Gbp` | 3663.729 | 25.3313 | 1.35681 × 10^10 |
| RP | `GAIA/GAIA4.Grp` | 2620.688 | 24.7747 | 8.12606 × 10^9 |

The Jy values and filter identifiers are in ESA's file. The zero points are those used for the archive magnitudes
(arXiv:2612.03531, section 2.1; [decisions.md](decisions.md), item 22). The linear reference value is 10^(0.4 · zero
point), derived by us.

Coupling:

```xml
<GROUP name="measure">
  <FIELDref ref="g_flux"            ucd="phot.flux"/>
  <FIELDref ref="g_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="g_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="g_mag"             ucd="phot.mag"/>
  <FIELDref ref="g_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="transit_acq_flags"  ucd="meta.code.qual"/>   <!-- per transit: shared by the three groups -->
  <FIELDref ref="transit_proc_flags" ucd="meta.code.qual"/>
</GROUP>
<GROUP name="measure">
  <FIELDref ref="bp_flux"            ucd="phot.flux"/>
  <FIELDref ref="bp_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="bp_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="bp_mag"             ucd="phot.mag"/>
  <FIELDref ref="bp_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="transit_acq_flags"  ucd="meta.code.qual"/>
  <FIELDref ref="transit_proc_flags" ucd="meta.code.qual"/>
</GROUP>
<!-- the same for rp_* -->
```

Fits. Each time is coupled with its own band, which `TIMESYS` alone cannot say.

The two transit-level flags are shared by the three groups; the proposal allows several flags for one value. The
CCD-level flags are left out: the file does not say which of their elements belong to which band.

## 2. Gaia DR4 epoch photometry per CCD

[Evidence](../evidence/esa_gaia_dr4_ccd_4295806720_20261207.xml). One G band, two kinds of CCD: the sky mapper (`sm_*`,
one value per transit) and the astrometric field (`af_*`, arrays of up to nine values, "CCD-level G band fluxes for
AF"). Each has a flux, its error, its signal-to-noise ratio, a magnitude and a time. ESA's one `PHOTCAL` group lists all
ten columns.

Calibration. As in case 1, for G; all `sm_*` and `af_*` fluxes are listed in the same three groups, because one
calibration serves both kinds of CCD.

Coupling: the proposal's example 5.2, two `measure` groups; the arrays of `af_*` are paired element by element. With
flags:

```xml
<GROUP name="measure">
  <FIELDref ref="sm_flux"            ucd="phot.flux"/>
  <FIELDref ref="sm_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="sm_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="sm_mag"             ucd="phot.mag"/>
  <FIELDref ref="sm_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="transit_acq_flags"  ucd="meta.code.qual"/>   <!-- per transit: in both groups -->
  <FIELDref ref="transit_proc_flags" ucd="meta.code.qual"/>
</GROUP>
<GROUP name="measure">
  <FIELDref ref="af_flux"            ucd="phot.flux"/>
  <FIELDref ref="af_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="af_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="af_mag"             ucd="phot.mag"/>
  <FIELDref ref="af_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="transit_acq_flags"  ucd="meta.code.qual"/>
  <FIELDref ref="transit_proc_flags" ucd="meta.code.qual"/>
</GROUP>
```

Fits. Which error, magnitude and time belong to `sm_flux` and which to `af_flux` is now in the metadata, not only in
the name prefixes.

The transit-level flags are in both groups. The CCD-level flags are left out: the file does not say which of their
elements belong to the sky mapper and which to the astrometric field.

## 3. TESS SPOC light curves (2-min and full-frame images)

[Evidence, 2-min](../evidence/mast_tess_spoc_2min_tic455790537_s16_excerpt_20261220.txt);
[evidence, TESS-SPOC full-frame images](../evidence/mast_hlsp_tess-spoc_tic374265995_s16_excerpt_20261220.txt), the same
layout with a 30-min cadence. Two fluxes from different processing stages, `SAP_FLUX` ("aperture photometry flux") and
`PDCSAP_FLUX` ("aperture phot. PDC flux"), each with its error, and the background `SAP_BKG`, all in e-/s; one `TIME`
(`BJD - 2457000, days`, `TIMESYS = 'TDB'`, `TIMEREF = 'SOLARSYSTEM'`) and one `QUALITY` for all of them;
`TIMEPIXR = 0.5`.

Annotation: the proposal's example 5.3. Two `measure` groups share `TIME` and `QUALITY`; `SAP_BKG` and `SAP_BKG_ERR`
are ancillary members of the `SAP_FLUX` group; one `PHOTCAL` group with the
zero point of the TESS Instrument Handbook (15,000 e⁻/s for magnitude 10; [decisions.md](decisions.md), item 24); the
`TIMEPIXR` group with 0.5.

Fits. `SAP_FLUX` and `PDCSAP_FLUX` cannot be computed from each other by a calibration, so they are two measurements in
two groups. `SAP_BKG` (`instr.background`) is an ancillary member, so a reader does not take the background for a
value, although its unit is the same, and knows which flux it belongs to. The file does not say whether it also
describes `PDCSAP_FLUX`, so it is not listed there.

Remarks:

- `TIMECORR` ("barycentric correction") and `CADENCENO` ("unique cadence number") are not times of the measurement and
  stay out of the groups. The centroids (`PSF_CENTR1`, `MOM_CENTR1` and others) could be ancillary members; the example
  leaves them out.
- The exposure time is not given per time stamp: `EXPOSURE` is the "time on source" for the whole sector (19.54 d).
  `t_exptime` is optional and is left out.

## 4. TESS QLP

[Evidence](../evidence/mast_hlsp_qlp_tic455790537_s16_excerpt_20261220.txt), the same star and sector as the SPOC file
of case 3. `SAP_FLUX`, and the detrended flux in three apertures, `KSPSAP_FLUX`, `KSPSAP_FLUX_SML`, `KSPSAP_FLUX_LAG`
(the header gives `BESTAP`, `SMALLAP` and `LARGEAP`); one error column, `KSPSAP_FLUX_ERR`; flux columns without a unit;
one `TIME` (`BJD-2457000, days`, `TIMESYS = 'TDB'`, `TIMEREF = 'SOLARSYSTEM'`) and one `QUALITY`; no `TIMEPIXR`.

```xml
<TIMESYS ID="btjd" refposition="BARYCENTER" timeorigin="2457000.0" timescale="TDB"/>

<GROUP name="PHOTCAL" ID="phot_sys-TESS-QLP" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="SAP_FLUX"/>
  <FIELDref ref="KSPSAP_FLUX"/>
  <FIELDref ref="KSPSAP_FLUX_SML"/>
  <FIELDref ref="KSPSAP_FLUX_LAG"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="TESS/TESS.Red"/>
  <!-- not stated in the file: the unit of the fluxes, so no zero point can be given -->
</GROUP>

<GROUP name="measure">
  <FIELDref ref="KSPSAP_FLUX"     ucd="phot.flux"/>
  <FIELDref ref="KSPSAP_FLUX_ERR" ucd="stat.error;phot.flux"/>
  <FIELDref ref="TIME"            ucd="time.epoch"/>
  <FIELDref ref="QUALITY"         ucd="meta.code.qual"/>
</GROUP>
<GROUP name="measure">
  <FIELDref ref="KSPSAP_FLUX_SML" ucd="phot.flux"/>
  <FIELDref ref="TIME"            ucd="time.epoch"/>
  <FIELDref ref="QUALITY"         ucd="meta.code.qual"/>
</GROUP>
<!-- the same for KSPSAP_FLUX_LAG and for SAP_FLUX -->
```

Fits. Each aperture is a measurement of its own, with the shared time and flag. The file does not say whether
`KSPSAP_FLUX_ERR` also holds for the other two apertures; the annotation gives it only to `KSPSAP_FLUX` **[ours]**, and
the provider could add it to the other groups if it does.

Remarks:

- The `PHOTCAL` group still gives the passband, although without a unit no zero point can be stated.
- No `TIMEPIXR`: the reader reports that the position of the time stamp is not stated (proposal, section 3.4).
- The fraction of the reference date is written `BJDREFR`, not `BJDREFF` as in the SPOC files; the annotation takes
  the reference date from `BJDREFI` and `BJDREFR` (2457000.0).

## 5. TESS TARS

[Evidence](../evidence/mast_hlsp_tars_tic374265995_s16_excerpt_20261010.txt). Two columns: `TIME` ("Time in BTJD (BJD -
2457000.0)", `TIMESYS = 'TDB'`) and `FLUX` ("Normalized flux"). No error, no quality flag, no `TIMEPIXR`; the exposure
is given, `XPOSURE = 0.02081298828125 / Exposure time [days]`.

```xml
<TIMESYS ID="btjd" refposition="BARYCENTER" timeorigin="2457000.0" timescale="TDB"/>

<GROUP name="PHOTCAL" ID="phot_sys-TESS-TARS" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="FLUX"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="TESS/TESS.Red"/>
  <!-- a normalised flux has no zero point -->
</GROUP>

<GROUP name="measure">
  <FIELDref ref="FLUX" ucd="phot.flux"/>
  <FIELDref ref="TIME" ucd="time.epoch"/>
</GROUP>

<GROUP>
  <FIELDref ref="TIME"/>
  <!-- not stated in the file: TIMEPIXR -->
  <PARAM name="t_exptime" ucd="time.duration;obs.exposure" datatype="double" unit="d" value="0.02081298828125"/>
</GROUP>
```

Fits. A value with only a time is a valid `measure` group. The exposure is given in the unit of the file (days).

Remark: `refposition="BARYCENTER"` rests on the column comment ("BJD"); the file has no `TIMEREF` card.

## 6. ATLAS forced photometry

[Evidence, result](../evidence/atlas_forcedphot_bt_com_excerpt_20261217.txt);
[evidence, description](../evidence/atlas_forcedphot_resultdesc_excerpt_20261220.txt). The provider describes the
columns used here as follows:

| Column | ATLAS description |
| --- | --- |
| `MJD` | "Modified Julian date of the start of the exposure (all exposures are 30s). Not corrected to Solar System barycentre" |
| `m` | "AB magnitude corresponding to the flux measurement" |
| `dm` | "error on m (in magnitudes)" |
| `uJy` | "flux in microJanskys" |
| `duJy` | "error on uJy" |
| `F` | "the ATLAS filter (typically c for cyan, or o for orange)" |
| `err` | "tphot error code normally 0 for the 2 parameter fit." |
| `mag5sig` | "five-sigma limit magnitude" |

And: "An AB magnitude (m) and flux in microJanskys (uJy) are related simply by m = -2.5*log10(uJy) + 23.9". The filter
bands and their throughput curves are in Tonry et al. (2018a), cited by the page.

The table is split by `F`, one table per filter, as the Note does (its section 4.2). For the `o` filter:

```xml
<TIMESYS ID="atlas_mjd" refposition="UNKNOWN" timeorigin="MJD-origin" timescale="UNKNOWN"/>

<!-- calibration of the magnitude, as the page states it: m = -2.5*log10(uJy) + 23.9 -->
<GROUP name="PHOTCAL" ID="phot_sys-ATLAS-o" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="m"/>
  <!-- not stated on the page: a filter identifier; the passband is in Tonry et al. (2018a) -->
  <PARAM name="zeroPointFlux" ucd="phot.flux.density" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="double" unit="uJy" value="1"/>
  <PARAM name="referenceMagnitude" ucd="phot.mag" utype="photDM:PhotCal.zeroPoint.referenceMagnitude.value" datatype="double" unit="mag" value="23.9"/>
  <PARAM name="zeroPointType" ucd="meta.code" utype="photDM:PhotCal.zeroPoint.type" datatype="char" arraysize="*" value="Pogson"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="AB"/>
</GROUP>

<GROUP name="measure">
  <FIELDref ref="uJy"  ucd="phot.flux.density"/>
  <FIELDref ref="duJy" ucd="stat.error;phot.flux.density"/>
  <FIELDref ref="m"    ucd="phot.mag"/>
  <FIELDref ref="dm"   ucd="stat.error;phot.mag"/>
  <FIELDref ref="MJD"  ucd="time.epoch"/>
  <FIELDref ref="err"  ucd="meta.code.qual"/>   <!-- [ours]: an error code of the fit, read as a quality flag -->
</GROUP>

<GROUP>
  <FIELDref ref="MJD"/>
  <PARAM name="TIMEPIXR" datatype="double" value="0"/>
  <PARAM name="t_exptime" ucd="time.duration;obs.exposure" datatype="double" unit="s" value="30"/>
</GROUP>
```

Fits. The page's own relation between `uJy` and `m` is written as a `Pogson` zero point in the unit of the flux, the
pattern the proposal uses for Gaia: zero-point flux 1 µJy, reference magnitude 23.9, as published. With it, `uJy` and
`m` are one measurement in one group. `uJy` is already a flux density in a physical unit and needs no calibration of
its own; a client gets Jy by the unit alone.

Remarks:

- "If the flux is negative, then a magnitude is still quoted and denoted with a negative sign." A client deriving `m`
  from `uJy` follows the formula only for positive fluxes; the sign convention of `m` is ATLAS's own.
- `mag5sig` is left out here, like the limit columns of other cases.
- `F` changes from row to row in the result (open issue 6); one table per filter avoids it.
- The page has a dated notice ("The c and o-band wallpaper was replaced at 2026-12-17 19:45 UTC"); it changes over
  time, so the evidence keeps its fetch date.

## 7. ASAS-SN Sky Patrol V3

[Evidence, star](../evidence/asassn_v3_star_24883984_excerpt_20261215.ecsv);
[evidence, transient, `sub_ref`](../evidence/asassn_v3_transient_9100_sub_ref_excerpt_20261215.ecsv). The richest case:

- the value as a flux density (`flux`, `flux_err`, mJy) and as a magnitude (`mag`, `mag_err`);
- `mag` holds "detected: magnitude; not detected: 5-sigma limit if one exists, else 99.999+zp", with a `detected` flag
  and a separate `limit` column ("5-sigma limiting magnitude");
- `quality` ("Q5 quality bits");
- three forms of one time: `bjd` ("BJD_TDB at mid-exposure"), `jd` ("JD (UTC) at mid-exposure"), `ut_date` ("UT
  date/time string of the image");
- `band` changes from row to row (`V` and `g` in the transient file);
- the aperture counts `counts`, `counts_err` (adu) with a per-row `zp` ("zero point at the star's position", mag);
- in `sub_ref`: `flux_err` is the "per-exposure uncertainty; shared reference term omitted", and the reference term
  ("shared by rows with the same reference_index") is in the file header, one value per reference image.

```xml
<TIMESYS ID="bjd_tdb" refposition="BARYCENTER" timeorigin="JD-origin" timescale="TDB"/>
<TIMESYS ID="jd_utc"  refposition="UNKNOWN"    timeorigin="JD-origin" timescale="UTC"/>   <!-- "JD (UTC)" names no position -->

<GROUP name="measure">
  <FIELDref ref="flux"     ucd="phot.flux.density"/>
  <FIELDref ref="flux_err" ucd="stat.error;phot.flux.density"/>
  <FIELDref ref="mag"      ucd="phot.mag"/>
  <FIELDref ref="mag_err"  ucd="stat.error;phot.mag"/>
  <FIELDref ref="bjd"      ucd="time.epoch;meta.main"/>   <!-- its FIELD refers to bjd_tdb -->
  <FIELDref ref="jd"       ucd="time.epoch"/>             <!-- its FIELD refers to jd_utc -->
  <FIELDref ref="quality"  ucd="meta.code.qual"/>
</GROUP>

<GROUP name="measure">
  <FIELDref ref="counts"     ucd="phot.flux"/>
  <FIELDref ref="counts_err" ucd="stat.error;phot.flux"/>
  <FIELDref ref="bjd"        ucd="time.epoch;meta.main"/>
  <FIELDref ref="jd"         ucd="time.epoch"/>
  <FIELDref ref="quality"    ucd="meta.code.qual"/>
</GROUP>

<GROUP>
  <FIELDref ref="bjd"/>
  <FIELDref ref="jd"/>
  <PARAM name="TIMEPIXR" datatype="double" value="0.5"/>   <!-- "at mid-exposure" -->
</GROUP>
```

Fits. The flux and the magnitude are one measurement; the two time forms differ in `TIMESYS`, as the proposal allows,
and `bjd` is the main one. The counts are another processing stage and form their own group. The provider states the
middle of the exposure in words, which the `TIMEPIXR` group states in the metadata.

Open:

- `mag` holds a limit in some rows, marked by `detected` (open issue 3). The `limit` column is left out here.
- `band` changes from row to row (open issue 6); one table per band avoids it.
- The calibration of `counts` is the per-row `zp`: a calibration that changes from row to row (open issue 6).
- The reference error of `sub_ref` is a term shared by many rows, stored outside the columns (open issues 4 and 6).
- `ut_date` has no time system of its own in the file; it is left out of the groups.
- The `PHOTCAL` groups of `flux` and `mag` are not shown: the file states the unit (mJy) and the band, but not the
  magnitude system or the zero-point flux.

## 8. AAVSO

[Evidence](../evidence/aavso_vsx_delim_header_20261210.txt) (header line only; the rows carry observer names). Columns
`JD`, `mag`, `uncert`, `band`, `fainterThan`, and others.

```xml
<GROUP name="measure">
  <FIELDref ref="mag"         ucd="phot.mag"/>
  <FIELDref ref="uncert"      ucd="stat.error;phot.mag"/>
  <FIELDref ref="JD"          ucd="time.epoch"/>
  <FIELDref ref="fainterThan" ucd="meta.code.error"/>   <!-- a limit flag: read as an ancillary member -->
</GROUP>
```

Fits, for the value, its error and its time.

Open:

- `fainterThan` marks rows in which `mag` is a limit (open issue 3). VizieR uses `meta.code.error` for such flags
  ([standards.md](standards.md), D); the proposal's role table has no role for it yet, so a reader takes it as an
  ancillary member and does not learn that `mag` is then a limit.
- `band` changes from row to row (open issue 6).
- The time scale of `JD` is not stated in the header line.

## 9. ASAS-3

[Evidence, data](../evidence/asas3_013725-4540.7_excerpt_20261220.txt);
[evidence, help page](../evidence/asas_explanations_excerpt_20261220.txt). One time (`HJD-2450000`), magnitudes in five
apertures (`MAG_0` … `MAG_4`), for each a "frame error describing average photometric quality of the frame"
(`MER_0` … `MER_4`), and a `GRADE` of the frame (A–D). The help page: "ERR_x are not individual photometric errors, but
average for the frame". A star may have several datasets (fields), each a table of its own.

```xml
<TIMESYS ID="hjd" refposition="HELIOCENTER" timeorigin="2450000.0" timescale="UNKNOWN"/>

<GROUP name="measure">
  <FIELDref ref="MAG_0" ucd="phot.mag"/>
  <FIELDref ref="MER_0" ucd="stat.error;phot.mag"/>   <!-- a frame average: open issue 4 -->
  <FIELDref ref="HJD"   ucd="time.epoch"/>
  <FIELDref ref="GRADE" ucd="meta.code.qual"/>
</GROUP>
<!-- the same for apertures 1 to 4, with the same HJD and GRADE -->
```

Fits. One time and one grade shared by five measurements.

Open:

- The kind of error (open issue 4): the frame average is written as a statistical error here, which it is not quite.
- The time scale of the HJD is not stated, and neither is the position of the time stamp within the exposure. Our own
  timing comparison suggests the start ([decisions.md](decisions.md), item 14), but that is not a provider statement,
  so no `TIMEPIXR` is given.

## 10. Mini-MegaTORTORA (MMT-9)

[Evidence](../evidence/mmt9_AA_And_excerpt_20261216.txt). `Mag` (white light), `MagCalib` ("MagCalib = Mag +
(B-V)*ColorTerm with B-V = 0.2674", with `ColorTerm` a column), one error `Magerr` for both, `Flags`; three forms of
the time: `Date`, `Time` and `MJD`.

```xml
<GROUP name="measure">
  <FIELDref ref="Mag"    ucd="phot.mag"/>
  <FIELDref ref="Magerr" ucd="stat.error;phot.mag"/>
  <FIELDref ref="MJD"    ucd="time.epoch"/>
  <FIELDref ref="Flags"  ucd="meta.code.qual"/>   <!-- the meaning of the bits is not in the file -->
</GROUP>
<GROUP name="measure">
  <FIELDref ref="MagCalib" ucd="phot.mag"/>
  <FIELDref ref="Magerr"   ucd="stat.error;phot.mag"/>   <!-- the same error column, not a copy -->
  <FIELDref ref="MJD"      ucd="time.epoch"/>
  <FIELDref ref="Flags"    ucd="meta.code.qual"/>
</GROUP>
```

Fits. `MagCalib` follows from `Mag` through a per-row colour term, not through a `PHOTCAL` group, so the two are
different measurements; the one error column is a member of both groups. With the Note's `ref` alone this cannot be
said, because the error column would have to point to two `PHOTCAL` groups.

Open:

- The `PHOTCAL` groups: the file states neither the passband of `Mag` nor the zero points.
- `Date` and `Time` are strings without a time system; they are left out of the groups. The time scale of `MJD` is
  not stated.

## 11. SDSS Stripe 82 (asinh magnitudes and maggies)

[Evidence, light curve](../evidence/sdss_s82_lmcc_lc_03_00_00.041_+00_56_14.995_excerpt_20261221.txt);
[evidence, column descriptions](../evidence/sdss_s82_lmcc_bramich2008_table3_excerpt_20261221.txt);
[evidence, SDSS documentation](../evidence/sdss_dr17_magnitudes_fluxcal_excerpt_20261221.txt). The Light-Motion Curve
Catalogue (Bramich et al. 2008) gives, for every point, a "PSF Luptitude" (an asinh magnitude) and a "PSF flux
normalised by the flux from a zero-th magnitude object" (a flux in maggies, f/f0), each with its error; the same for an
exponential profile; "Heliocentric Julian date (days)"; a "Photometric Calibration Tag" (1 = Calibrated, 0 =
Uncalibrated) and two object flags. A file has "exactly five rows for each epoch (one row for each wave band)". Many u
points have a negative flux and a finite asinh magnitude.

Annotation: the proposal's example 5.5, an `Asinh` group for the magnitude and a `LinearFlux` group for the flux, both
with f0 = 3631 Jy; b = 1.4 × 10^-10 for u from the SDSS documentation.

Fits. The flux and the asinh magnitude are one measurement; both calibrations give the same Jy, also for negative
fluxes. The PSF and the exponential-profile values are two measurements, in two groups that share the time and flags.

Open:

- The light curve files give neither b nor f0; they come from the SDSS documentation, and SDSS is only "close to"
  AB (uAB = uSDSS − 0.04 mag).
- The band changes from row to row (open issue 6); one table per band avoids it.
- The offset of the time column is not stated. **[ours]** The values (near 51800) are HJD − 2400000.5: in 46,170 points
  (the first 300 files of `LMCC.RA_03_to_04.tar.bz2`) the day fractions lie between 0.1 and 0.5, that is 02:24–12:00
  UT, night at Apache Point Observatory; with the origin 2400000 the observations would fall in daytime. The time scale
  is not stated.
- "Photometric Zero Point", a "Fractional flux offset applied to the flux values", is already applied and is left out.

## 12. unTimely (WISE W1 and W2, Vega nanomaggies)

[Evidence, epoch catalogue](../evidence/untimely_0000m016_w1_e000_excerpt_20261222.txt);
[evidence, column descriptions](../evidence/unwise_catalogs_page_excerpt_20261222.txt);
[evidence, paper](../evidence/untimely_meisner2022_excerpt_20261222.txt). The unTimely Catalog (Meisner, Caselden &
Schlafly 2022, arXiv:2209.14327) gives one FITS detection catalogue per tile, band and epoch; each epoch is a
time-resolved unWISE coadd, here of the frames between MJD 55366.303 and 55369.412. The light curve of an object is
the set of its rows in the epoch catalogues of its tile: the release at NERSC holds no light curve files (only the
tile directories and an index), and the paper (2022) says that "It would also be useful to have an unTimely Catalog 'light curve service'". The columns, as described on
the unWISE catalogue page: `flux` ("flux (Vega nMgy)") and `dflux` ("uncertainty in flux (statistical only)");
`fluxlbs` ("local-background-subtracted flux (Vega nMgy)") and `dfluxlbs`; `sky` ("sky (Vega nMgy)"); `qf` ("quality
factor"), `flags_unwise` and `flags_info`; and, new in unTimely, `MJDMIN` ("MJD value of earliest contributing
exposure"), `MJDMAX` ("MJD value of latest contributing exposure") and `MJDMEAN` ("mean of MJDMIN and MJDMAX"). The
FITS columns have no `TUNIT`; the primary header gives `MAGZP = 22.5 / Magnitude zeropoint (in Vega mag)`. The page
states: "the Vega magnitude of a source is given by 22.5−2.5log(flux)", and "m_W1,AB = m_W1,Vega + 2.699" (W2:
+ 3.339).

Annotation, W1, for a table that holds the rows of one object from all epochs:

```xml
<TIMESYS ID="mjd" refposition="UNKNOWN" timeorigin="MJD-origin" timescale="UNKNOWN"/>

<GROUP name="PHOTCAL" ID="phot_sys-W1-Vega" ucd="phot" utype="PhotDM:PhotCal">
  <DESCRIPTION>WISE W1: unWISE Vega nanomaggies to Vega magnitudes</DESCRIPTION>
  <FIELDref ref="flux"/>
  <FIELDref ref="fluxlbs"/>
  <PARAM name="filterIdentifier"   … value="WISE/WISE.W1"/>
  <PARAM name="photCalIdentifier"  ucd="meta.id" utype="photDM:PhotCal.identifier" datatype="char" arraysize="*" value="unWISE/W1/Vega"/>   <!-- [ours] -->
  <PARAM name="zeroPointType"      … value="Pogson"/>
  <PARAM name="zeroPointFlux"      ucd="phot.flux" … unit="" value="1"/>
  <PARAM name="referenceMagnitude" ucd="phot.mag"  … unit="mag" value="22.5"/>
  <PARAM name="magnitudeSystem"    … value="Vega"/>
</GROUP>

<GROUP name="PHOTCAL" ID="phot_sys-W1-AB" ucd="phot" utype="PhotDM:PhotCal">
  <DESCRIPTION>WISE W1: unWISE Vega nanomaggies to AB magnitudes (22.5 + 2.699)</DESCRIPTION>
  <FIELDref ref="flux"/>
  <FIELDref ref="fluxlbs"/>
  <PARAM name="filterIdentifier"   … value="WISE/WISE.W1"/>
  <PARAM name="photCalIdentifier"  ucd="meta.id" utype="photDM:PhotCal.identifier" datatype="char" arraysize="*" value="unWISE/W1/AB"/>     <!-- [ours] -->
  <PARAM name="zeroPointType"      … value="Pogson"/>
  <PARAM name="zeroPointFlux"      ucd="phot.flux" … unit="" value="1"/>
  <PARAM name="referenceMagnitude" ucd="phot.mag"  … unit="mag" value="25.199"/>
  <PARAM name="magnitudeSystem"    … value="AB"/>
</GROUP>

<GROUP name="measure">
  <FIELDref ref="flux"         ucd="phot.flux"/>
  <FIELDref ref="dflux"        ucd="stat.error;phot.flux"/>
  <FIELDref ref="MJDMEAN"      ucd="time.epoch;meta.main"/>
  <FIELDref ref="MJDMIN"       ucd="time.start"/>
  <FIELDref ref="MJDMAX"       ucd="time.end"/>
  <FIELDref ref="flags_unwise" ucd="meta.code.qual"/>
  <FIELDref ref="flags_info"   ucd="meta.code.qual"/>
</GROUP>
<GROUP name="measure">
  <FIELDref ref="fluxlbs"      ucd="phot.flux"/>
  <FIELDref ref="dfluxlbs"     ucd="stat.error;phot.flux"/>
  <FIELDref ref="MJDMEAN"      ucd="time.epoch;meta.main"/>
  <FIELDref ref="MJDMIN"       ucd="time.start"/>
  <FIELDref ref="MJDMAX"       ucd="time.end"/>
  <FIELDref ref="flags_unwise" ucd="meta.code.qual"/>
  <FIELDref ref="flags_info"   ucd="meta.code.qual"/>
</GROUP>
```

Fits. `flux` and `fluxlbs` come from two ways of treating the background and cannot be computed from each other, so
they are two measurements in two groups that share the times and flags. The three time columns have three roles
(start, end and the main time stamp), which the proposal allows. The flux has two calibrations of the same type, Vega
and AB magnitudes, both stated by the provider; they are told apart by `photCalIdentifier` (proposal, section 3.3).
As in SDSS (case 11), the flux has no unit because it is a fraction of a zero-point flux, here 10^-9 of the flux of a
Vega magnitude 0 object.

Open:

- The release holds no light curves, only epoch catalogues; the annotation above is for a table that someone
  builds from them.
- No identifier is given for the two calibrations; the identifiers above are **[ours]**.
- The time scale and reference position of the MJD values are not stated, and neither is the point of the exposure to
  which `MJDMIN` and `MJDMAX` refer. A coadd spans days (here 3.1 d), and `MJDMEAN` is the middle of that span, not of
  one exposure; the proposal's `TIMEPIXR` speaks of one exposure, so the start and end columns state more here.
- `sky` would be an ancillary member (`instr.background`), but the documentation does not say which of the two fluxes
  it describes, so it is left out. `qf`, a "PSF-weighted fraction of pixels contributing to this detection", has no
  exact UCD; it is left out too.
- The page recommends "subtracting 4 mmag from unWISE W1 and 32 mmag from unWISE W2 fluxes" to agree with AllWISE,
  for the unWISE Catalog; whether this holds for unTimely is not said. The paper suggests "zeropoint recalibration
  offsets on a per (band, epoch, coadd id) triplet basis", which it has not computed; such offsets would be a
  calibration that changes from row to row (open issue 6).
- Some fluxes are zero or negative (1 of 34,163 rows in this file); the provider gives no asinh calibration.

## 13. What the cases show

| Case | Coupling fits | Open |
| --- | --- | --- |
| 1 Gaia DR4 epoch | yes | — |
| 2 Gaia DR4 per CCD | yes | — |
| 3 TESS SPOC | yes | — |
| 4 TESS QLP | yes | whether the one error column holds for all apertures (provider) |
| 5 TESS TARS | yes | — |
| 6 ATLAS | yes | filter per row (6); no filter identifier on the page |
| 7 ASAS-SN V3 | yes | limit in the value column (3); band and zero point per row (6); shared reference error (4, 6) |
| 8 AAVSO | yes | limit flag (3); band per row (6) |
| 9 ASAS-3 | yes | kind of error (4) |
| 10 MMT-9 | yes | — |
| 11 SDSS Stripe 82 | yes | band per row (6); b and f0 only in the documentation |
| 12 unTimely | yes | no light curve file; time scale and time stamp of a coadd not stated; calibration identifiers ours |

The `measure` group fits every case: no case needs a new element or a new kind of group. What remains open is already
in the proposal's open issues.

The cases also show that providers often do not state what calibration and time need (zero point, magnitude system,
time scale, position of the time stamp). The annotation cannot add what a file does not say; it makes visible what is
missing.
