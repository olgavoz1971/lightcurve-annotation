# Annotated cases

This document applies the proposal [Light curve annotation](../proposal/light-curve-annotation.md) to every light curve
we use as evidence: the cases of [coupling-group.md](coupling-group.md), §1, and ATLAS forced photometry. It checks
whether the proposal fits all of them, and lists what remains open. The proposal itself shows only a few of these
annotations (its section 5).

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

Open:

- Two transit-level flags of the same kind (`meta.code.qual`) in one group: the proposal allows each role once (open
  issue 3).
- `phot_ccd_proc_flags` ("CCD-level information on PhotPipe processing") and `xp_ccd_info_flags` ("CCD-level
  information on the input BP/RP observations") are arrays. The file does not say which element belongs to which band
  or CCD, so they are left out of the groups.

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

Open:

- Several flags of one kind, as in case 1 (open issue 3).
- The CCD-level flags (`ccd_acq_flags`, `ccd_proc_flags`, `ccd_proc_geom`, `phot_ccd_proc_flags`) are arrays. The file
  does not say whether their elements follow the `af_*` arrays or also include the sky mapper, so they are left out.
  The proposal says nothing yet about how arrays of different lengths are paired.

## 3. TESS SPOC light curves (2-min and full-frame images)

[Evidence, 2-min](../evidence/mast_tess_spoc_2min_tic455790537_s16_excerpt_20261220.txt);
[evidence, TESS-SPOC full-frame images](../evidence/mast_hlsp_tess-spoc_tic374265995_s16_excerpt_20261220.txt), the same
layout with a 30-min cadence. Two fluxes from different processing stages, `SAP_FLUX` ("aperture photometry flux") and
`PDCSAP_FLUX` ("aperture phot. PDC flux"), each with its error, and the background `SAP_BKG`, all in e-/s; one `TIME`
(`BJD - 2457000, days`, `TIMESYS = 'TDB'`, `TIMEREF = 'SOLARSYSTEM'`) and one `QUALITY` for all of them;
`TIMEPIXR = 0.5`.

Annotation: the proposal's example 5.3. Two `measure` groups share `TIME` and `QUALITY`; one `PHOTCAL` group with the
zero point of the TESS Instrument Handbook (15,000 e⁻/s for magnitude 10; [decisions.md](decisions.md), item 24); the
`TIMEPIXR` group with 0.5.

Fits. `SAP_FLUX` and `PDCSAP_FLUX` cannot be computed from each other by a calibration, so they are two measurements in
two groups. `SAP_BKG` and `SAP_BKG_ERR` are in no `measure` group, so a reader does not take the background for a
measurement, although its unit is the same.

Remarks:

- `TIMECORR` ("barycentric correction") and `CADENCENO` ("unique cadence number") are not times of the measurement and
  stay out of the groups.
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
[evidence, description](../evidence/atlas_forcedphot_resultdesc_excerpt_20261220.txt). Columns `MJD`, `m`, `dm`, `uJy`,
`duJy`, `F` (the filter, `o` in the excerpt), `err`, `chi/N`, `mag5sig` and others. The description says: "Modified
Julian date of the start of the exposure (all exposures are 30s). Not corrected to Solar System barycentre".

Annotation: the proposal's example 5.4 (time system `UNKNOWN`, `TIMEPIXR` = 0, `t_exptime` = 30 s), with one table per
filter, as the Note does (its section 4.2). A `PHOTCAL` group for `uJy` and `m` is needed as for every flux:

```xml
<GROUP name="PHOTCAL" ID="phot_sys-ATLAS-o" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="uJy"/>
  <FIELDref ref="m"/>
  <!-- not stated in our evidence: the filter identifier, the magnitude system and the zero point of m -->
</GROUP>
```

Open:

- Our evidence quotes the description of `MJD` only. The other columns (`err`, `chi/N`, `mag5sig`, …) are described
  on the same ATLAS page; they are not annotated here until that description is in the evidence.
- A filter column (`F`) that changes from row to row: open issue 7.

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

- `mag` holds a limit in some rows, marked by `detected` (open issue 4); `limit` is a column of its own, and the
  proposal's role table has no role for a limit.
- `band` changes from row to row (open issue 7); one table per band avoids it.
- The calibration of `counts` is the per-row `zp`: a calibration that changes from row to row (open issue 7).
- The reference error of `sub_ref` is a term shared by many rows, stored outside the columns (open issues 5 and 7).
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
  <FIELDref ref="fainterThan" ucd="meta.code.error"/>   <!-- a limit flag: role not in the proposal -->
</GROUP>
```

Fits, for the value, its error and its time.

Open:

- `fainterThan` marks rows in which `mag` is a limit (open issue 4). VizieR uses `meta.code.error` for such flags
  ([standards.md](standards.md), D); the proposal's role table has no role for it yet.
- `band` changes from row to row (open issue 7).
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
  <FIELDref ref="MER_0" ucd="stat.error;phot.mag"/>   <!-- a frame average: open issue 5 -->
  <FIELDref ref="HJD"   ucd="time.epoch"/>
  <FIELDref ref="GRADE" ucd="meta.code.qual"/>
</GROUP>
<!-- the same for apertures 1 to 4, with the same HJD and GRADE -->
```

Fits. One time and one grade shared by five measurements.

Open:

- The kind of error (open issue 5): the frame average is written as a statistical error here, which it is not quite.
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

## 11. What the cases show

| Case | Coupling fits | Open |
| --- | --- | --- |
| 1 Gaia DR4 epoch | yes | several flags of one kind (3); CCD-level flag arrays |
| 2 Gaia DR4 per CCD | yes | several flags of one kind (3); CCD-level flag arrays |
| 3 TESS SPOC | yes | — |
| 4 TESS QLP | yes | whether the one error column holds for all apertures (provider) |
| 5 TESS TARS | yes | — |
| 6 ATLAS | yes | filter per row (7); other columns not yet in our evidence |
| 7 ASAS-SN V3 | yes | limit in the value column (4); limit column; band and zero point per row (7); shared reference error (5, 7) |
| 8 AAVSO | yes | limit flag (4); band per row (7) |
| 9 ASAS-3 | yes | kind of error (5) |
| 10 MMT-9 | yes | — |

The `measure` group fits every case: no case needs a new element or a new kind of group. What remains open is already
in the proposal's open issues, except two points:

- arrays of different lengths in one table (Gaia per-CCD flags): how their elements are paired;
- a separate limit column (ASAS-SN `limit`), for which the role table has no role.

The cases also show that providers often do not state what calibration and time need (zero point, magnitude system,
time scale, position of the time stamp). The annotation cannot add what a file does not say; it makes visible what is
missing.
