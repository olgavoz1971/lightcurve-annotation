# Light curve annotation

**Status: first draft, for discussion. This is not an IVOA document.**

This document proposes an extension of the IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1
(Nebot et al.; dated 2020-05-05 on its title page, published 2023-11-22,
<https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/>), called **"the Note"** below. It keeps what the
Note defines and adds what is needed for a light curve to be interpreted from its metadata alone.

## Abstract

Light curves published by different archives can be read and compared by software only if the metadata say what each
column is and how the columns relate. The Note defines a calibration group (`PHOTCAL`) and reuses `TIMESYS` for this.
Real light curves show three gaps: which error, time and flags belong to which value is not stated; the calibration
terms are incomplete and cannot describe fluxes in instrumental units; and the moment of the exposure to which a time
stamp refers is not stated. We propose a coupling group, a completed calibration group, and a statement of the time
stamp position, using only existing VOTable elements and terms from existing IVOA and FITS standards.

## Conformance-related definitions

The words "MUST", "SHALL", "SHOULD", "MAY", "RECOMMENDED", and "OPTIONAL" are to be interpreted as described in
RFC 2119.

## 1 Introduction

The Note describes how a light curve is published in a VOTable: a `PHOTCAL` group per photometric band, columns
referencing it, a `TIMESYS` for the time columns, and ObsCore `PARAM`s marking the table as a light curve. The aim of
this document is that a deterministic, rule-based script, reading only the metadata and never the column names, can
recognise the role of each column, pair each value with its error, time and flags, convert between fluxes, magnitudes
and calibrated units, and interpret the time stamps.

Light curves from real archives show where the Note, as it stands, is not enough:

- **Coupling.** The Note connects a column only to its calibration. In a table with more than one value (several
  bands, several measurements per row, or several algorithms), nothing says which error, time and flags belong to which
  value; only the column names suggest it.
- **Calibration.** The `PHOTCAL` terms are a subset of the Photometry Data Model (PhotDM) and partly inconsistent with
  PhotDM 1.1: the zero point has a magnitude UCD but a flux unit, and the type of zero point (Pogson, asinh, linear) and
  the reference magnitude are missing. Fluxes in instrumental units, such as electrons per second, cannot be calibrated
  from the metadata.
- **Time stamp.** A time stamp may refer to the start, the middle or the end of the exposure, and archives differ in
  this. The Note does not say how to state it.

We propose:

1. **A coupling group** (`measure`): a `GROUP` that lists one value together with its errors, times and flags, each with
   its role stated on the `FIELDref`. It is separate from the calibration group: `PHOTCAL` says how a value is
   calibrated, `measure` says what belongs together.
2. **A completed calibration group**: the `PHOTCAL` terms aligned with PhotDM 1.1, with the zero-point type and the
   reference magnitude added, and zero points allowed in any flux unit.
3. **The time stamp position**: `TIMEPIXR`, taken from FITS, stating where in the exposure a time stamp lies.

Nothing here needs a new VOTable element or attribute, and files that follow the Note stay valid (section 4).

## 2 Use cases

The Note's use cases (supernova classification, long-term analysis of variable stars, microlensing events, follow-up
of supernovae) all require that photometry of one object be combined, in one band or in several. Combining needs three
things the Note does not give: which error and time belong to which value, a calibration that works in any unit, and
the position of each time stamp in its exposure. The use cases below describe the data that make this hard. Each is
taken from files the archives publish (see [evidence](../evidence/README.md)).

### UC1 Absolute calibration from the metadata alone

If the data are calibrated, a script obtains a physical flux (e.g. in Jy) from a magnitude, or from a flux in
instrumental units. Gaia DR4 publishes fluxes in electrons per second and magnitudes in the Vega system; its `PHOTCAL`
groups give a zero point in Jy only.

### UC2 Several bands in one table

Gaia DR4 epoch photometry gives G, BP and RP in one row, each with its own time (`g_obs_time`, `bp_obs_time`,
`rp_obs_time`). A script must take each band's time for that band's flux.

### UC3 Several measurements of one band in one row

Gaia DR4 per-CCD photometry gives, in each row, one value from the sky mapper (`sm_flux`, with its error, magnitude and
time) and up to nine from the astrometric field (`af_flux` and the others, as arrays). All are in the G band, under one
calibration. A script must pair each value with its own error and time.

### UC4 Several algorithms in one file

A TESS light curve from the SPOC pipeline gives two fluxes for the same data: simple aperture photometry (`SAP_FLUX`)
and the corrected flux (`PDCSAP_FLUX`), each with its error, sharing one `TIME` and one `QUALITY` flag. Next to them is
the background (`SAP_BKG`), a flux in the same unit that is not a measurement of the target. A script must find each
flux with its error, time and flags, and must not take the background for a value.

### UC5 Position of the time stamp in the exposure

TESS states that its time stamps refer to the middle of the exposure (`TIMEPIXR = 0.5` in the FITS header). ATLAS
forced photometry gives "Modified Julian date of the start of the exposure (all exposures are 30s)". A script that
combines the two must know this; with exposures of tens of seconds to minutes, the difference matters for fast
variability and for timing.

## 3 Annotation

### 3.1 Kept from the Note

- The `PHOTCAL` group, its `name`, `ID`, `utype="PhotDM:PhotCal"`, `ucd="phot"` and `DESCRIPTION` (Note, section 3.1).
- Its `PARAM`s `filterIdentifier`, `zeroPointFlux`, `magnitudeSystem` and `effectiveWavelength`, with their names and
  utypes (Note, section 3.1); section 3.3 changes one UCD and widens the unit.
- `TIMESYS` for time columns, and the rule that a column referencing a `TIMESYS` can be used as an independent
  variable (Note, section 3.2).
- The ObsCore `PARAM`s `dataproduct_type="timeseries"` and `dataproduct_subtype="lightcurve"` (Note, section 3.2).
- One `TABLE` per band when the band changes from row to row (Note, section 4.2).

### 3.2 Coupling: the `measure` group

A `measure` group couples one measured value with the columns that belong to it. VOTable 1.5 already provides the
means: a `GROUP` for "a value and its error" (section 4.9), and `FIELDref` elements that "may have a utype and ucd
attribute" (section 9.1).

- The `GROUP` **MUST** have `name="measure"`.
- It lists its members with `FIELDref`.
- Each `FIELDref` **MUST** carry a `ucd` stating the member's role:

  | Role | UCD on the `FIELDref` |
  | --- | --- |
  | value | `phot.flux…`, `phot.mag…` |
  | statistical error | `stat.error;…` |
  | systematic error | `stat.error.sys;…` |
  | signal-to-noise ratio | `stat.snr;…` |
  | time | `time.epoch`, `time.start`, `time.end` |
  | quality flag | `meta.code.qual` |

Rules:

1. A group holds one measurement: one value, or several forms of the same value (a flux and the magnitude derived from
   it). Each form is connected to a `PHOTCAL` group. An error belongs to the form named by the second word of its UCD
   (`stat.error;phot.flux`, `stat.error;phot.mag`).
2. Each other role occurs at most once per group. Several time members are allowed when they differ in role or in the
   `TIMESYS` they reference; one of them MAY be marked as the main one with `meta.main`, as the Note's own example does
   (`time.epoch;meta.main`, Note section 4.1).
3. A column MAY be a member of several `measure` groups: one time or one flag shared by several values.
4. A signal-to-noise ratio is not an error. A reader MAY derive the error from it only when the group has no error
   member.
5. Array columns in one group are paired element by element.
6. When `measure` groups are present, the dependent variables of the table are their values, and the independent
   variable of each value is the time member of its group.
7. Readers MAY fall back to the UCD of the `FIELD` when a `FIELDref` has none, and SHOULD say that they did so.

A column is connected to its `PHOTCAL` group as in the Note, with the `ref` attribute, or by being listed in the
`PHOTCAL` group with a `FIELDref`. Both ways are valid and add up.

### 3.3 Calibration: `PHOTCAL` completed

Changes to the Note's `PARAM`s:

- **`zeroPointFlux`**: the `ucd` describes the zero-point flux itself, `phot.flux.density` for a flux density (as in
  PhotDM 1.1, Appendix C), instead of `phot.mag;arith.zp`. The `unit` may be any flux unit, not only Jy: PhotDM 1.1
  leaves "the characterization of the type of flux to the units" (section 3.4.1). A zero point for a flux column in
  instrumental units is given in the unit of that column.

New OPTIONAL `PARAM`s, from PhotDM 1.1 (section 3.4 and Appendix C); when absent, the PhotDM defaults apply:

| `name` | `ucd` | `utype` | value |
| --- | --- | --- | --- |
| `zeroPointType` | `meta.code` | `photDM:PhotCal.zeroPoint.type` | `Pogson` (default), `Asinh` or `LinearFlux`; readers also accept PhotDM's integers 0, 1, 2 |
| `referenceMagnitude` | `phot.mag` | `photDM:PhotCal.zeroPoint.referenceMagnitude.value` | the magnitude the zero-point flux produces, `unit="mag"`; default 0 |
| `softeningParameter` | `phot.calib` | `photDM:AsinhZeroPoint.softeningParameter` | for `Asinh` only |

Utypes are compared without regard to letter case (SSA 1.1, section 2.11).

With these terms, a flux in electrons per second gets its own `PHOTCAL` group: a zero-point flux of 1 in the unit of the
column, and the magnitude it produces as `referenceMagnitude` (section 5.1).

### 3.4 Time stamp position

- The position of the time stamp within the exposure is given as a `PARAM` named `TIMEPIXR`, from FITS 4.0
  (section 9.4.2): "the position within the pixel, from 0.0 to 1.0, to which the time-stamp refers". It is a fraction,
  so it holds for any exposure length.
- The `PARAM` stands in a `GROUP` that lists the time column by `FIELDref`, following VOTable 1.5, section 4.9 (a
  `PARAM` in a `GROUP` describes the `FIELD`s it references).
- Writers SHOULD give the middle of the exposure and state it with `TIMEPIXR` = 0.5.
- A missing `TIMEPIXR` means "not stated". A reader MAY assume 0.5, but must say so. This departs on purpose from the
  FITS default: many existing light curves do not use the middle.
- The exposure time is OPTIONAL. If given, it is a column, or a `PARAM` when constant, with the UCD
  `time.duration;obs.exposure`.

## 4 Compatibility with the Note

- A file that follows the Note stays valid.
- A file that uses this extension is read by a client that knows only the Note as before: the `PHOTCAL` groups, the
  `ref` attributes and `TIMESYS` are unchanged, and the new groups are ignored.
- Existing files may carry the Note's UCD `phot.mag;arith.zp` on `zeroPointFlux`; readers SHOULD accept it.

## 5 Serialisation examples

The examples use the columns of real files (see [evidence](../evidence/README.md)); `DATA` and unrelated columns are
omitted. Values in square brackets are still to be filled in from the providers' documentation.

### 5.1 Gaia DR4 epoch photometry (UC1, UC2)

Columns as published by ESA; the `TIMESYS` is ESA's. Shown for G; BP and RP follow the same pattern.

```xml
<TIMESYS ID="time_frame" refposition="BARYCENTER" timeorigin="2455197.5" timescale="TCB"/>

<!-- calibration of the magnitude: ESA's group, with the zero-point UCD corrected -->
<GROUP name="PHOTCAL" ID="phot_sys-G" ucd="phot" utype="PhotDM:PhotCal">
  <DESCRIPTION>Gaia G filter, DR4</DESCRIPTION>
  <FIELDref ref="g_mag"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="GAIA/GAIA4.G"/>
  <PARAM name="zeroPointFlux" ucd="phot.flux.density" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="float" unit="Jy" value="3328.164"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="Vega"/>
  <PARAM name="effectiveWavelength" ucd="em.wl.effective" utype="photDM:PhotometryFilter.spectralLocation.value" datatype="float" unit="Angstrom" value="6395.0"/>
</GROUP>

<!-- calibration of the flux in electrons per second -->
<GROUP name="PHOTCAL" ID="phot_sys-G-e" ucd="phot" utype="PhotDM:PhotCal">
  <DESCRIPTION>Gaia G filter, DR4, flux in electrons per second</DESCRIPTION>
  <FIELDref ref="g_flux"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="GAIA/GAIA4.G"/>
  <PARAM name="zeroPointFlux" ucd="phot.flux" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="float" unit="'electron'.s**-1" value="1"/>
  <PARAM name="referenceMagnitude" ucd="phot.mag" utype="photDM:PhotCal.zeroPoint.referenceMagnitude.value" datatype="float" unit="mag" value="[G zero point, Gaia DR4 documentation]"/>
  <PARAM name="zeroPointType" ucd="meta.code" utype="photDM:PhotCal.zeroPoint.type" datatype="char" arraysize="*" value="Pogson"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="Vega"/>
</GROUP>

<!-- coupling: one group per band -->
<GROUP name="measure">
  <FIELDref ref="g_flux"            ucd="phot.flux"/>
  <FIELDref ref="g_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="g_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="g_mag"             ucd="phot.mag"/>
  <FIELDref ref="g_obs_time"        ucd="time.epoch"/>
</GROUP>
<!-- the same for bp_* and rp_* -->
```

A script reads: `g_flux` and `g_mag` are two forms of one measurement, with `g_flux_error` as the error of the flux and
`g_obs_time` as the time. The flux converts to a Vega magnitude with its own `PHOTCAL` group, and the magnitude to Jy
with the other.

### 5.2 Gaia DR4 per-CCD photometry (UC3)

ESA's `PHOTCAL` group for G (as in 5.1) stays as published. Two `measure` groups are added:

```xml
<GROUP name="measure">
  <FIELDref ref="sm_flux"            ucd="phot.flux"/>
  <FIELDref ref="sm_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="sm_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="sm_mag"             ucd="phot.mag"/>
  <FIELDref ref="sm_obs_time"        ucd="time.epoch"/>
</GROUP>
<GROUP name="measure">   <!-- arrays: element i with element i -->
  <FIELDref ref="af_flux"            ucd="phot.flux"/>
  <FIELDref ref="af_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="af_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="af_mag"             ucd="phot.mag"/>
  <FIELDref ref="af_obs_time"        ucd="time.epoch"/>
</GROUP>
```

### 5.3 TESS SPOC light curve (UC4, UC5)

Columns and time keywords as in the SPOC FITS file (`TIME` is BJD − 2457000 in TDB; `TIMEPIXR = 0.5`). The filter
identifier is the one of the SVO Filter Profile Service.

```xml
<TIMESYS ID="btjd" refposition="BARYCENTER" timeorigin="2457000.0" timescale="TDB"/>

<GROUP name="PHOTCAL" ID="phot_sys-TESS" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="SAP_FLUX"/>
  <FIELDref ref="PDCSAP_FLUX"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="TESS/TESS.Red"/>
  <PARAM name="zeroPointFlux" ucd="phot.flux" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="float" unit="'electron'.s**-1" value="1"/>
  <PARAM name="referenceMagnitude" ucd="phot.mag" utype="photDM:PhotCal.zeroPoint.referenceMagnitude.value" datatype="float" unit="mag" value="[TESS zero point, TESS documentation]"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="Vega"/>
</GROUP>

<GROUP name="measure">
  <FIELDref ref="SAP_FLUX"     ucd="phot.flux"/>
  <FIELDref ref="SAP_FLUX_ERR" ucd="stat.error;phot.flux"/>
  <FIELDref ref="TIME"         ucd="time.epoch"/>      <!-- the same column ... -->
  <FIELDref ref="QUALITY"      ucd="meta.code.qual"/>
</GROUP>
<GROUP name="measure">
  <FIELDref ref="PDCSAP_FLUX"     ucd="phot.flux"/>
  <FIELDref ref="PDCSAP_FLUX_ERR" ucd="stat.error;phot.flux"/>
  <FIELDref ref="TIME"            ucd="time.epoch"/>   <!-- ... in both groups -->
  <FIELDref ref="QUALITY"         ucd="meta.code.qual"/>
</GROUP>

<GROUP>
  <FIELDref ref="TIME"/>
  <PARAM name="TIMEPIXR" datatype="double" value="0.5"/>
</GROUP>
```

`SAP_BKG` is in no `measure` group, so it is not a dependent variable of the table (rule 6), although its unit is that
of the fluxes.

### 5.4 ATLAS forced photometry (UC5)

Columns as in the ATLAS result (`MJD`, `uJy`, `duJy`, `m`, `dm`); one table per filter (Note, section 4.2). The time
stamp is the start of a 30 s exposure; the description says the MJD is "not corrected to Solar System barycentre" but
does not name the time scale.

```xml
<TIMESYS ID="atlas_mjd" refposition="TOPOCENTER" timeorigin="MJD-origin" timescale="UNKNOWN"/>

<GROUP name="measure">
  <FIELDref ref="uJy"  ucd="phot.flux.density"/>
  <FIELDref ref="duJy" ucd="stat.error;phot.flux.density"/>
  <FIELDref ref="m"    ucd="phot.mag"/>
  <FIELDref ref="dm"   ucd="stat.error;phot.mag"/>
  <FIELDref ref="MJD"  ucd="time.epoch"/>
</GROUP>

<GROUP>
  <FIELDref ref="MJD"/>
  <PARAM name="TIMEPIXR" datatype="double" value="0"/>
  <PARAM name="exposure" ucd="time.duration;obs.exposure" datatype="double" unit="s" value="30"/>
</GROUP>
```

## 6 Open issues

1. The name of the coupling group (`measure`, from the Meas 1.0 class `Measure`, or `measurement`), and whether it gets
   a `utype`.
2. Roles as UCDs on the `FIELDref` (section 3.2) or as utypes built from Meas 1.0 terms.
3. More than one quality flag of one kind for one value (e.g. Gaia: per transit and per CCD).
4. A value column that holds a limit in some rows, marked by a flag.
5. The kind of an error that is not a per-measurement statistical error (e.g. a frame average, or a term shared by many
   rows).
6. The name of the `TIMEPIXR` group, and the UCD and utype of its `PARAM`.
7. A calibration that changes from row to row (a filter column), kept open by the Note (GitHub issue #6).

## References

- IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1, 2023-11-22.
- VOTable Format Definition, version 1.5, IVOA Recommendation 2025-01-16.
- IVOA Photometry Data Model, version 1.1, IVOA Recommendation 2022-11-01.
- Measurements Data Model, version 1.0, IVOA Recommendation 2022-10-04.
- The UCD1+ controlled vocabulary, version 1.6, IVOA Endorsed Note 2024-12-18.
- Simple Spectral Access Protocol, version 1.1, IVOA Recommendation 2012-02-10.
- Definition of the Flexible Image Transport System (FITS), version 4.0, 2018.
- RFC 2119, Key words for use in RFCs to indicate requirement levels, 1997.

Full entries and links: [references.md](../references.md).

## Appendix A: Differences from the Note, with justification

| Section | Difference | Justification |
| --- | --- | --- |
| 3.2 | New `measure` group with roles on `FIELDref` | [coupling-group.md](../discussion/coupling-group.md) |
| 3.2 | A column connected to `PHOTCAL` by `ref` or `FIELDref` | coupling-group.md, §4 |
| 3.3 | `zeroPointFlux` UCD `phot.flux.density`; any flux unit | [decisions.md](../discussion/decisions.md), items 9, 10 |
| 3.3 | `zeroPointType` as a word; `referenceMagnitude` with unit `mag`; `softeningParameter` | decisions, items 11, 12; [standards.md](../discussion/standards.md) |
| 3.3 | Utypes compared without regard to letter case | decisions, item 8 |
| 3.4 | `TIMEPIXR`; exposure time optional | decisions, items 13, 14 |
