# Light curve annotation

**Status: first draft, for discussion. This is not an IVOA document.**

This document proposes an extension of the IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1
(Nebot et al.; dated 2020-05-05 on its title page, published 2023-11-22,
<https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/>), called **"the Note"** below. It keeps what the
Note defines and adds what is needed for a light curve to be interpreted from its metadata alone.

## Abstract

Light curves published by different archives can be read and compared by software only if the metadata say what each
column is and how the columns relate. The Note gives the basis for this: a calibration group (`PHOTCAL`) and the use of
`TIMESYS`. The variety of light curves that archives publish suggests three extensions: stating which error, time and
flags belong to which value; calibration terms that also cover fluxes in instrumental units and calibrations refined
after release; and the moment of the exposure to which a time stamp refers. We propose a coupling group, an extended calibration group, and a statement of
the time stamp position, using only existing VOTable elements and terms from existing IVOA and FITS standards.

## Acknowledgments

We would like to thank the authors of the Note, version 0.1, whose work this proposal builds on, and the authors of the
Photometry Data Model, whose terms it reuses.

## Conformance-related definitions

The words "MUST", "SHALL", "SHOULD", "MAY", "RECOMMENDED", and "OPTIONAL" are to be interpreted as described in
RFC 2119.

## 1 Introduction

The Note describes how a light curve is published in a VOTable: a `PHOTCAL` group per photometric band, columns
referencing it, a `TIMESYS` for the time columns, and ObsCore `PARAM`s marking the table as a light curve. It gives a
simple, practical basis, and providers use it: ESA for Gaia DR4, GAVO and ARI for earlier Gaia releases. The aim of
this document is that a deterministic, rule-based script, reading only the metadata and never the column names, can
recognise the role of each column, pair each value with its error, time and flags, convert between fluxes, magnitudes
and calibrated units, and interpret the time stamps.

In its authors' words, the Note "can be taken as a test case of a more general purpose model", and they left some
topics for a wider discussion. The variety of light curves that archives publish shows where an extension would help:

- **Coupling.** The Note connects a column to its calibration; the association of a value with its error was left for
  "a larger context" (GitHub issue #9 of the Note). In a table with more than one value (several bands, several
  measurements per row, or several algorithms), the metadata do not yet say which error, time and flags belong to which
  value; only the column names suggest it.
- **Calibration.** The `PHOTCAL` terms take from the Photometry Data Model (PhotDM) what magnitudes with a zero point
  in Jy need. PhotDM 1.1, published in 2022 after the Note was drafted, offers more: the type of zero point (Pogson,
  asinh, linear), the reference magnitude and an identifier of the calibration, and it gives the zero-point flux a flux
  UCD. With these, fluxes in instrumental units, such as electrons per second, can also be calibrated from the
  metadata, and a calibration refined after release can be added beside the old one.
- **Time stamp.** A time stamp may refer to the start, the middle or the end of the exposure, and archives differ in
  this. This is outside the scope of the Note.

We propose:

1. **A coupling group** (`measure`): a `GROUP` that lists one value together with its errors, times, flags and the
   quantities that describe its conditions, each with a UCD on its `FIELDref` from which its role follows. It is separate from the calibration group: `PHOTCAL` says how a value is
   calibrated, `measure` says what belongs together.
2. **An extended calibration group**: the `PHOTCAL` terms aligned with PhotDM 1.1, with the zero-point type, the
   reference magnitude and an identifier of the calibration added, and zero points allowed in any flux unit. A flux in
   instrumental units (e.g. electrons per second) may then be connected to more than one `PHOTCAL` group: for
   example, a Pogson one for magnitudes and a linear one for fluxes in Jy. When a provider refines a calibration after
   release, the refined one is published as an additional group beside the old one, and the identifier tells them
   apart.
3. **The time stamp position**: `TIMEPIXR`, taken from FITS, stating where in the exposure a time stamp lies.

Nothing here needs a new VOTable element or attribute, and files that follow the Note stay valid (section 4).

## 2 Use cases

The Note's use cases (supernova classification, long-term analysis of variable stars, microlensing events, follow-up
of supernovae) hold for this proposal as well. Besides them, the use cases below describe data that a script cannot yet
interpret from the metadata alone. Each is taken from what the archives publish (see [evidence](../evidence/README.md)).

### UC1 Absolute calibration from the metadata alone

If the data are calibrated, a script obtains a physical flux (e.g. in Jy) from a magnitude, or from a flux in
instrumental units. Gaia DR4 publishes fluxes in electrons per second and magnitudes in the Vega system; its `PHOTCAL`
groups give a zero point in Jy only. Gaia DR4 also gives magnitudes without errors; the error follows from the flux
error, if the script knows that the magnitude was computed from that flux.

### UC2 Several values in one row

Gaia DR4 per-CCD photometry gives, in each row, one value from the sky mapper (`sm_flux`, with its error, magnitude and
time) and up to nine from the astrometric field (`af_flux` and the others, as arrays). All are in the G band, under one
calibration. Gaia DR4 epoch photometry gives G, BP and RP in one row, each with its own time and calibration. A script
must pair each value with its own error and time.

### UC3 Several algorithms in one file

A TESS light curve from the SPOC pipeline gives two fluxes for the same data: simple aperture photometry (`SAP_FLUX`)
and the corrected flux (`PDCSAP_FLUX`), each with its error, sharing one `TIME` and one `QUALITY` flag. Next to them is
the background (`SAP_BKG`, with its error), a flux in the same unit that is not a measurement of the target but
describes the conditions of one, e.g. for masking points where the background is high. A script must find each flux
with its error, time and flags, must not take the background for a value, and must know which flux it belongs to.

### UC4 Position of the time stamp in the exposure

TESS states that its time stamps refer to the middle of the exposure (`TIMEPIXR = 0.5` in the FITS header). ATLAS
forced photometry gives "Modified Julian date of the start of the exposure (all exposures are 30s)". A script that
combines the two must know this; with exposures of tens of seconds to minutes, the difference matters for fast
variability and for timing.

### UC5 Faint and negative fluxes

Forced photometry and difference imaging give fluxes that can be zero or negative. They are measurements, not missing
data. Rubin publishes such fluxes in nJy: "Forced fluxes on difference images can be negative. It is not recommended
to convert forced fluxes to magnitudes, but if they are positive, … the corresponding AB magnitude (m) is:
m = -2.5log(f) + 31.4". SDSS publishes asinh magnitudes, which "behave reasonably at low signal-to-noise ratio and even
at negative values of flux, where the logarithm in the Pogson magnitude fails", and fluxes relative to the flux of a
zero-magnitude object (maggies). The SDSS Stripe 82 light curves give both for every point. A script must know that a
magnitude is an asinh magnitude, and with which softening parameter, or it reads faint points as Pogson magnitudes; and
it must calibrate a flux that has no unit because it is a fraction of the zero-point flux.

### UC6 A calibration refined after release

Gaia DR4 computed the magnitudes in its archive with the zero points of an intermediate passband set, v3.4 (for G,
25.6237), and published the official set, v3.5, next to it (for G, 25.6273, "recommended"). ESA asks users "to
align the published archive magnitudes with the official v3.5 photometric system" by small offsets, and states that the
fluxes in e⁻ s⁻¹ "are unaffected by these zero-point shifts" (ESA, Gaia DR4 passbands page and its files
`zeropt_v3.4.txt` and `zeropt_v3.5.txt`). One flux then has two published calibrations, and the magnitude column was
made with one of them. A script must tell the calibrations apart from the metadata, and scripts written for the first
one must not break when the second is added.

### Requirements

The use cases lead to the following requirements on the annotation.

1. **Compatibility.** Files that follow the Note stay valid, and a client that knows only the Note reads a file using
   this extension as before.
2. **No new elements.** Only elements and attributes that VOTable 1.5 already has are used, and terms are taken from
   existing standards (PhotDM, Meas, the UCD list, FITS).
3. **One concept per group.** Calibration, coupling and the time stamp position are stated in separate groups, so each
   statement is made once and in one place.
4. **Metadata only.** Roles and relations of columns are stated in the metadata. A client never needs the column names.
5. **Stability.** A refined calibration is added, not replaced: a script written for the earlier calibration finds it
   unchanged.

## 3 Annotation

### 3.1 Kept from the Note

- The `PHOTCAL` group, its `name`, `ID`, `utype="PhotDM:PhotCal"`, `ucd="phot"` and `DESCRIPTION` (Note, section 3.1).
- Its `PARAM`s `filterIdentifier`, `zeroPointFlux`, `magnitudeSystem` and `effectiveWavelength`, with their names and
  utypes (Note, section 3.1); section 3.3 discusses the UCD of `zeroPointFlux` and widens its unit.
- `TIMESYS` for time columns, and the rule that a column referencing a `TIMESYS` can be used as an independent
  variable (Note, section 3.2).
- The ObsCore `PARAM`s `dataproduct_type="timeseries"` and `dataproduct_subtype="lightcurve"` (Note, section 3.2).
- One `TABLE` per band when the band changes from row to row (Note, section 4.2).

### 3.2 The `measure` `GROUP`

The `measure` group couples one measurement with the columns that belong to it: its errors, its time or times, its
quality flags, and the quantities that describe its conditions. It does not describe calibration; each value is calibrated through its `PHOTCAL` group (section 3.3).
VOTable 1.5 already provides the means: a `GROUP` for "a value and its error" (section 4.9), and `FIELDref` elements
that "may have a utype and ucd attribute" (section 9.1).

The group is defined by the following terms:

- **`name="measure"`** The name of the `GROUP` **MUST** be set to `measure`.
- **`FIELDref`** The members of the group are listed with `FIELDref` elements. Each `FIELDref` **MUST** carry a `ucd`
  attribute stating the role of the member in the group:

  | Role | UCD on the `FIELDref` |
  | --- | --- |
  | value | `phot.flux…`, `phot.mag…` |
  | statistical error | `stat.error;…` |
  | systematic error | `stat.error.sys;…` |
  | signal-to-noise ratio | `stat.snr;…` |
  | time | `time.epoch`, `time.start`, `time.end` |
  | quality flag | `meta.code.qual` |
  | ancillary quantity | any other UCD, e.g. `instr.background`, `instr.obsty.seeing`, `obs.airMass`, `pos.cartesian.x`, `time.duration;obs.exposure` |

- **`DESCRIPTION`** OPTIONAL.

Constraints:

- A `measure` group **MUST** hold one measurement: one value, which **MAY** be given both as a flux and as a magnitude
  (e.g. Gaia `g_flux` and `g_mag`). Values that cannot be computed from each other by their calibration, such as TESS
  `SAP_FLUX` and `PDCSAP_FLUX`, are different measurements and go into different groups. Each value **MUST** be
  connected to a `PHOTCAL` group, with the `ref` attribute as in the Note or by being listed in the `PHOTCAL` group with
  a `FIELDref`; both ways are valid and add up.
- An error belongs to the member whose UCD begins with the second word of the error's UCD: `stat.error;phot.flux` to
  the `phot.flux` member, `stat.error;phot.mag` to the `phot.mag` member, `stat.error;instr.background` to the
  `instr.background` member.
- An ancillary member describes the conditions of the measurement and is not a value. A background flux is therefore
  written `instr.background`, not `phot.flux`.
- A group holds at most one flux member and at most one magnitude member. Each of them has at most one statistical
  error, one systematic error and one signal-to-noise ratio, following Meas 1.0 [meas.003] for the errors.
- A group **MUST** have at least one time member. Several time members **MAY** be given when they differ in role or
  in the `TIMESYS` they reference. One of them **MAY** be marked as the main one with `meta.main`, as the Note's own
  example does (`time.epoch;meta.main`, Note section 4.1).
- Several quality flags **MAY** be given: providers often publish more than one flag for one measurement. A reader
  keeps them all.
- A column **MAY** be a member of several `measure` groups, for one time or one flag shared by several values.

### 3.3 Calibration: `PHOTCAL` extended

**Members.** A `PHOTCAL` group calibrates values. An error is converted through its value (section 3.5), never by the
group alone. Writers SHOULD NOT list errors, signal-to-noise ratios, times or flags in a `PHOTCAL` group; in files that
follow the Note, an error that references the group with `ref` is accepted.

Changes to the Note's `PARAM`s:

- **`zeroPointFlux`**: the `ucd` describes the zero-point flux itself, `phot.flux.density` for a flux density (as in
  PhotDM 1.1, Appendix C). The `unit` may be any flux unit, not only Jy: PhotDM 1.1 leaves "the characterization of the
  type of flux to the units" (section 3.4.1). A zero point for a flux column in instrumental units is given in the unit
  of that column, with a matching UCD (e.g. `phot.flux`).

**On the UCD of the zero-point flux.** We propose that the UCD of `zeroPointFlux` matches its unit: `phot.flux.density`,
optionally with `;arith.zp`, so that a reader does not take the zero point for a magnitude. This is the UCD that PhotDM
1.1 gives for this utype (Appendix C), and the SVO Filter Profile Service writes it so. The Note gives
`phot.mag;arith.zp`, and the providers that follow the Note write it so. We think this is confusing: the first word of a
UCD names the quantity, here a magnitude, while the unit and the value describe a flux. Readers continue to accept it in
files that follow the Note (section 4).

Further `PARAM`s from PhotDM 1.1 (section 3.4 and Appendix C) are listed below. A client always needs the zero-point
type and the reference magnitude to apply a calibration. When `zeroPointType` or `referenceMagnitude` is absent, the
PhotDM default in the table is implied, and writers MAY omit either of them when its value is the default. The
softening parameter has no usable default and MUST be given for `Asinh`.

| `name` | `ucd` | `utype` | value; default when absent |
| --- | --- | --- | --- |
| `zeroPointType` | `meta.code` | `photDM:PhotCal.zeroPoint.type` | `Pogson`, `Asinh` or `LinearFlux`; default `Pogson` |
| `referenceMagnitude` | `phot.mag` (for `LinearFlux`: the UCD of the value column) | `photDM:PhotCal.zeroPoint.referenceMagnitude.value` | the reference value, `unit="mag"` (for `LinearFlux`: the unit of the value column); default 0 (for `LinearFlux`: 1) |
| `softeningParameter` | `phot.calib` | `photDM:AsinhZeroPoint.softeningParameter` | for `Asinh`, dimensionless, `unit=""` (VOUnits 1.1, section 2.8); no default |
| `photCalIdentifier` | `meta.id` | `photDM:PhotCal.identifier` | an identifier of the calibration, `datatype="char"`; no default; required when a column has two groups of the same `zeroPointType` (see "Refined calibrations" below) |

Utypes are compared without regard to letter case (SSA 1.1, section 2.11).

**`PARAM` or `PARAMref`.** A calibration term MAY be given in the `PHOTCAL` group as a `PARAMref` to a `PARAM` of the
table, instead of a `PARAM` of its own. VOTable 1.5 allows this: a `GROUP` may hold "any mixture of FIELDreferences,
PARAMeters, PARAMreferences and other GROUPs" (section 4.9), and a `PARAMref` may carry a `utype` and a `ucd` (section
9.1). The `PARAMref` carries the term's `utype`, and the reader takes the value, unit and datatype from the referenced
`PARAM`. This suits light curves built on the fly from a database: the filter identifier, the zero point and the
effective wavelength are often already `PARAM`s of the table, and the group refers to them instead of repeating them,
so each value is written once.

**On the zero-point type as a word.** PhotDM 1.1 defines the type as an integer (section 3.4.4, Table 2: 0 Pogson,
1 Asinh, 2 LinearFlux; Appendix C: `int`, default 0). The words are the names of PhotDM's zero-point classes, and
PhotDM's own MIVOT example writes `"Pogson"` as a string; so does the SVO Filter Profile Service. We propose the word,
which explains itself in the file. Readers SHOULD also accept the integers.

**Note on the reference magnitude.** `referenceMagnitude` could be left at 0 and the whole zero point put into
`zeroPointFlux`: for Gaia G, the flux in electrons per second that gives magnitude 0, a number of order 10^10. Such a
number is unfamiliar to researchers. Gaia publishes its zero point as a magnitude, the magnitude of a flux of 1 electron
per second, and that number should be recognisable in the file. A flux in electrons per second therefore gets a
`PHOTCAL` group with `zeroPointFlux` = 1 in the unit of the column and `referenceMagnitude` = the published zero point:
for Gaia DR4 G, 25.6237, the zero point the Gaia team used to convert the archive fluxes into magnitudes
(arXiv:2612.03531, section 2.1).

For `LinearFlux`, PhotDM uses the same attribute for "the measurement of reference" (section 3.7). The
`referenceMagnitude` `PARAM` then holds no magnitude but a value in the unit of the column it calibrates. For a flux in
electrons per second: `ucd="phot.flux"`, `unit="'electron'.s**-1"`, and its value is the measurement that corresponds
to `zeroPointFlux`.

#### Two calibrations for one flux

A flux in instrumental units can be calibrated in two ways, both with PhotDM terms only:

- a `Pogson` zero point converts it to magnitudes (m = mR − 2.5 log10(f / f0); for Gaia G, f0 = 1 e⁻/s and
  mR = 25.6237, as above);
- a `LinearFlux` zero point converts it directly to a flux in Jy: F = f0 · m / mR (PhotDM 1.1, section 3.7), where m is
  the flux in electrons per second, f0 a flux in Jy and mR the measurement in electrons per second that corresponds to
  it.

For Gaia DR4 G, the linear zero point is f0 = 3328.164 Jy (ESA's zero-point flux for G) with mR = 1.77615 × 10^10 e⁻/s,
the G flux of a star of G = 0, 10^(0.4 · 25.6237) (derived by us from the Gaia zero point). The two numbers are
independent: when a new Jy calibration appears, only f0 changes; when the magnitude zero point changes, only mR.
Written with six significant digits, mR adds a rounding error of about 3 × 10^-7, far below the precision of the zero
point itself (10^-4 mag).

The two routes give the same result: going through the magnitude, F = 3328.164 · 10^(−0.4 · (25.6237 − 2.5 log10 f))
= 3328.164 · f / 10^(0.4 · 25.6237), which is the linear conversion. The linear group states this factor once.

Consequences:

- The flux column is connected to two `PHOTCAL` groups. The VOTable `ref` attribute holds one identifier only, so
  both groups list the column by `FIELDref` (section 3.2).
- A client chooses the group by its `zeroPointType`: `Pogson` for magnitudes, `LinearFlux` for physical fluxes; and,
  among groups of the same type, by their `photCalIdentifier`.
- Magnitude columns become optional. A provider may publish only the flux and its error; a client derives the
  magnitude and its error from the `Pogson` group, and the flux in Jy from the `LinearFlux` group, where the relative
  error is unchanged.

PhotDM describes linear zero points as "commonly used in Radio, Far Infrared and X-ray spectral ranges" for "relative
linear flux measurements". Using them for instrumental fluxes in the optical extends their use, not their meaning.

#### Refined calibrations

A refined calibration is added as a new `PHOTCAL` group; the old group stays, so that a script written for it finds it
unchanged (UC6). Each group then carries its own `photCalIdentifier`, which PhotDM 1.1 defines as "a unique identifier
of the Photometry calibration instance". Two groups of the same `zeroPointType` for one column MUST have different
identifiers, and a script chooses between them by identifier; no group is marked as preferred. The `DESCRIPTION` of
each group explains the difference to people.

For Gaia DR4 G (UC6), the flux `g_flux` keeps its `Pogson` group with 25.6237 and gets a second one with 25.6273; a
`LinearFlux` group gets a second one with the new mR (see "Two calibrations for one flux"). The flux values do not change. The magnitude
column `g_mag` keeps the group it was computed with. A provider that connects a column to its group with the `ref`
attribute keeps `ref` on the original group and lists the new group by `FIELDref` only, so that a client that knows
only the Note reads the file as before. Providers SHOULD keep the `ID` of a group the same in later files and never
reuse it for another calibration.

A flux in instrumental units needs only a new group when the zero point is refined, while magnitudes must be shifted
or recomputed. This is one more reason to publish the instrumental fluxes.

### 3.4 Time stamp position

- The position of the time stamp within the exposure is given as a `PARAM` named `TIMEPIXR`, from FITS 4.0
  (section 9.4.2): "the position within the pixel, from 0.0 to 1.0, to which the time-stamp refers". It is a fraction,
  so it holds for any exposure length.
- The `PARAM` stands in a `GROUP` that lists the time column by `FIELDref`, following VOTable 1.5, section 4.9 (a
  `PARAM` in a `GROUP` describes the `FIELD`s it references).
- Writers SHOULD give the middle of the exposure and state it with `TIMEPIXR` = 0.5.
- A missing `TIMEPIXR` means "not stated". A reader MAY assume 0.5, but SHOULD report that it did so. This departs on
  purpose from the FITS default: many existing light curves do not use the middle.
- The exposure time is OPTIONAL. If given, it is a column, or a `PARAM` when constant, with the UCD
  `time.duration;obs.exposure`.

### 3.5 Interpretation by clients

This section is a reader's guide: it describes, in words, how a client can use the annotation. It adds no requirement
on writers.

**Find the measurements and the roles of their members.**

1. Collect the `GROUP`s with `name="measure"`. Each is one measurement.
2. In each, read the `ucd` of every `FIELDref`. Its first words give the role (table in section 3.2). A `FIELDref`
   without a `ucd` MAY be read with the UCD of its `FIELD`; the client should report that it did so.
3. If the table has no `measure` group, fall back to the Note: every column referencing a `PHOTCAL` group is a value,
   except a column whose UCD begins with `stat.error`, `stat.error.sys` or `stat.snr`; every column referencing a
   `TIMESYS` is a time; and the pairing is unknown.

**Couple the columns.**

1. In a group, the values are the members with the role value (a flux value, a magnitude value, or both); each error
   belongs to the member whose UCD begins with the second word of the error's UCD.
2. The time of a value is the time member of its group (the one marked `meta.main` if there are several).
3. Array columns in one group are paired element by element.
4. A signal-to-noise ratio is not an error. The error MAY be derived from it (value / ratio) only when the group has no
   error member.
5. The dependent variables of the table are the values of the `measure` groups. Ancillary members (e.g. a background
   flux) and columns in no `measure` group are not dependent variables, whatever their unit.

**Convert a flux in electrons per second into Jy (Gaia DR4, section 5.1).**

1. In the `measure` group, the flux value `g_flux` (unit `'electron'.s**-1`) is found.
2. Among the `PHOTCAL` groups of `g_flux`, the one with `zeroPointType` = `LinearFlux` gives f0 = 3328.164 Jy and
   mR = 1.77615 × 10^10 e⁻/s. The flux density is F = f0 · f / mR (PhotDM 1.1, section 3.7).
3. The relative error is kept: σ_F / F = σ_f / f, with σ_f from the error member of the flux value.
4. Check, through the magnitude: the `Pogson` group of `g_flux` gives m = 25.6237 − 2.5 log10(f / 1 e⁻/s), and the
   magnitude's own `PHOTCAL` group gives F = 3328.164 · 10^(−m/2.5) Jy, the same value.

**Derive a missing magnitude error (Gaia DR4, section 5.1).**

1. `g_mag` has no error member. It is in the same `measure` group as `g_flux`, so it is the same measurement expressed
   as a magnitude (section 3.2), and the error of the flux can be carried over.
2. The flux value has an error member (`stat.error;phot.flux`) and a signal-to-noise ratio (`stat.snr;phot.flux`,
   equal to f / σ_f).
3. The magnitude's `PHOTCAL` group gives `zeroPointType` (`Pogson` when absent). To first order:
   - `Pogson`: σ_m = (2.5 / ln 10) · σ_f / f ≈ 1.0857 · σ_f / f, or 1.0857 / SNR when only the ratio is given;
   - `Asinh` (derived from the formula in PhotDM 1.1, section 3.6.3): σ_m = (2.5 / ln 10) · σ_f / sqrt(f² + (2 b f0)²), with the zero-point flux f0
     and the softening parameter b of the magnitude's `PHOTCAL` group, and f, σ_f expressed in the unit of f0 (if
     needed, converted with the flux's own `PHOTCAL` group first);
   - `LinearFlux`: the relative error carries over unchanged.
4. The approximation holds when σ_f / f is small; for faint points the magnitude error is not symmetric. The client
   should report that the error was derived, not published.
5. Errors are carried over only between values of one group: different measurements (e.g. TESS `SAP_FLUX` and
   `PDCSAP_FLUX`) do not share errors.

**Shift a time stamp to the middle of the exposure.**

1. Take `TIMEPIXR` p of the time column, and the exposure E (column or `PARAM`).
2. The middle of the exposure is t_mid = t + (0.5 − p) · E. For ATLAS (section 5.4): p = 0, E = 30 s, so 15 s are added.
3. Without `TIMEPIXR`, the position is unknown; a client that assumes the middle should say so.

## 4 Compatibility with the Note

- A file that follows the Note stays valid.
- A file that uses this extension is read by a client that knows only the Note as before: the `PHOTCAL` groups, the
  `ref` attributes and `TIMESYS` are unchanged, and the new groups are ignored.
- Readers keep accepting the Note's UCD `phot.mag;arith.zp` on `zeroPointFlux` (section 3.3).

## 5 Serialisation examples

The examples use the columns of real files (see [evidence](../evidence/README.md)); `DATA` and unrelated columns are
omitted.

### 5.1 Gaia DR4 epoch photometry (UC1, UC2)

Columns as published by ESA; the `TIMESYS` is ESA's. Shown for G; BP and RP follow the same pattern.

```xml
<TIMESYS ID="time_frame" refposition="BARYCENTER" timeorigin="2455197.5" timescale="TCB"/>

<!-- calibration of the magnitude -->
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
  <PARAM name="referenceMagnitude" ucd="phot.mag" utype="photDM:PhotCal.zeroPoint.referenceMagnitude.value" datatype="float" unit="mag" value="25.6237"/>
  <PARAM name="zeroPointType" ucd="meta.code" utype="photDM:PhotCal.zeroPoint.type" datatype="char" arraysize="*" value="Pogson"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="Vega"/>
</GROUP>

<!-- linear calibration of the same flux, directly to Jy -->
<GROUP name="PHOTCAL" ID="phot_sys-G-lin" ucd="phot" utype="PhotDM:PhotCal">
  <DESCRIPTION>Gaia G filter, DR4: flux in electrons per second to Jy</DESCRIPTION>
  <FIELDref ref="g_flux"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="GAIA/GAIA4.G"/>
  <PARAM name="zeroPointType" ucd="meta.code" utype="photDM:PhotCal.zeroPoint.type" datatype="char" arraysize="*" value="LinearFlux"/>
  <PARAM name="zeroPointFlux" ucd="phot.flux.density" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="double" unit="Jy" value="3328.164"/>
  <PARAM name="referenceMagnitude" ucd="phot.flux" utype="photDM:PhotCal.zeroPoint.referenceMagnitude.value" datatype="double" unit="'electron'.s**-1" value="1.77615e10"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="Vega"/>
</GROUP>

<!-- coupling: one group per band -->
<GROUP name="measure">
  <FIELDref ref="g_flux"            ucd="phot.flux"/>
  <FIELDref ref="g_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="g_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="g_mag"             ucd="phot.mag"/>
  <FIELDref ref="g_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="transit_acq_flags"  ucd="meta.code.qual"/>   <!-- per transit: shared by the three bands -->
  <FIELDref ref="transit_proc_flags" ucd="meta.code.qual"/>
</GROUP>
<!-- the same for bp_* and rp_*, with the same two flag columns -->
```

A script reads: `g_flux` and `g_mag` are the flux value and the magnitude value of one measurement, with
`g_flux_error` as the error of the flux and `g_obs_time` as the time. `g_flux` has two calibrations: the `Pogson` group
converts it to a Vega magnitude, the `LinearFlux` group directly to Jy (section 3.3). The value 1.77615 × 10^10 e⁻/s is
10^(0.4 · 25.6237), derived by us from the Gaia zero point. Without the `g_mag` column, the file would lose no
information.

### 5.2 Gaia DR4 per-CCD photometry (UC2)

ESA's `PHOTCAL` group for G (as in 5.1) stays as published. Two `measure` groups are added:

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
<GROUP name="measure">   <!-- arrays: element i with element i -->
  <FIELDref ref="af_flux"            ucd="phot.flux"/>
  <FIELDref ref="af_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="af_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="af_mag"             ucd="phot.mag"/>
  <FIELDref ref="af_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="transit_acq_flags"  ucd="meta.code.qual"/>
  <FIELDref ref="transit_proc_flags" ucd="meta.code.qual"/>
</GROUP>
```

The flags given per CCD (`ccd_acq_flags` and others, arrays) are left out: the file does not say which of their
elements belong to the sky mapper and which to the astrometric field.

### 5.3 TESS SPOC light curve (UC3, UC4)

Columns and time keywords as in the SPOC FITS file (`TIME` is BJD − 2457000 in TDB; `TIMEPIXR = 0.5`). The filter
identifier is the one of the SVO Filter Profile Service.

```xml
<TIMESYS ID="btjd" refposition="BARYCENTER" timeorigin="2457000.0" timescale="TDB"/>

<GROUP name="PHOTCAL" ID="phot_sys-TESS" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="SAP_FLUX"/>
  <FIELDref ref="PDCSAP_FLUX"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="TESS/TESS.Red"/>
  <PARAM name="zeroPointFlux" ucd="phot.flux" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="float" unit="'electron'.s**-1" value="15000"/>
  <PARAM name="referenceMagnitude" ucd="phot.mag" utype="photDM:PhotCal.zeroPoint.referenceMagnitude.value" datatype="float" unit="mag" value="10"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="Vega"/>
</GROUP>

<GROUP name="measure">
  <FIELDref ref="SAP_FLUX"     ucd="phot.flux"/>
  <FIELDref ref="SAP_FLUX_ERR" ucd="stat.error;phot.flux"/>
  <FIELDref ref="TIME"         ucd="time.epoch"/>      <!-- the same column ... -->
  <FIELDref ref="QUALITY"      ucd="meta.code.qual"/>
  <FIELDref ref="SAP_BKG"      ucd="instr.background"/>
  <FIELDref ref="SAP_BKG_ERR"  ucd="stat.error;instr.background"/>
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

The zero point is written as the TESS Instrument Handbook states it: "The TESS cameras create 15,000 e− /s for a star
of m = 10" (version 0.1, draft of 6 December 2018, section 6.7.1, p. 37), that is 20.44 mag for 1 e⁻/s. The source does
not say whether this applies to `SAP_FLUX`, to `PDCSAP_FLUX` or to both; here both are connected to the group. The
Handbook gives the figure as an approximation, in a section on saturation.

`SAP_BKG` ("aperture phot. background flux") and its error are ancillary members of the `SAP_FLUX` group, so the
background is not a dependent variable of the table (section 3.5), although its unit is that of the fluxes. The file
does not say whether the background also describes `PDCSAP_FLUX`, so it is not listed there.

### 5.4 ATLAS forced photometry (UC4)

Columns as in the ATLAS result (`MJD`, `uJy`, `duJy`, `m`, `dm`); one table per filter (Note, section 4.2). The time
stamp is the start of a 30 s exposure; the description says the MJD is "not corrected to Solar System barycentre" but
names neither the time scale nor the reference position, so both are `UNKNOWN`.

```xml
<TIMESYS ID="atlas_mjd" refposition="UNKNOWN" timeorigin="MJD-origin" timescale="UNKNOWN"/>

<!-- calibration of the magnitude, as ATLAS states it: m = -2.5*log10(uJy) + 23.9 -->
<GROUP name="PHOTCAL" ID="phot_sys-ATLAS-o" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="m"/>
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
</GROUP>

<GROUP>
  <FIELDref ref="MJD"/>
  <PARAM name="TIMEPIXR" datatype="double" value="0"/>
  <PARAM name="t_exptime" ucd="time.duration;obs.exposure" datatype="double" unit="s" value="30"/>
</GROUP>
```

The calibration is the one the ATLAS description gives: `m` is an "AB magnitude", and "An AB magnitude (m) and flux in
microJanskys (uJy) are related simply by m = -2.5*log10(uJy) + 23.9"; it is written as a `Pogson` zero point in the unit
of the flux, as for Gaia (section 3.3). `uJy` is already a flux density in a physical unit. The description gives no
filter identifier; it refers to Tonry et al. (2018a) for the passbands.

### 5.5 SDSS Stripe 82 light curve (UC5)

Columns of the SDSS Stripe 82 Light-Motion Curve Catalogue (Bramich et al. 2008, Table 3). The catalogue is plain text,
so the `FIELD` names here are ours. A file gives five rows per epoch, one per band; the example shows the u band, one
table per band (Note, section 4.2). The softening parameter (b = 1.4 × 10^-10 for u) and the zero-point flux (3631 Jy)
are those of the SDSS documentation; the light curve files give neither.

```xml
<TIMESYS ID="hjd" refposition="HELIOCENTER" timeorigin="MJD-origin" timescale="UNKNOWN"/>

<!-- calibration of the asinh magnitude -->
<GROUP name="PHOTCAL" ID="phot_sys-u-asinh" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="psf_lup"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="SLOAN/SDSS.u"/>
  <PARAM name="zeroPointType" ucd="meta.code" utype="photDM:PhotCal.zeroPoint.type" datatype="char" arraysize="*" value="Asinh"/>
  <PARAM name="zeroPointFlux" ucd="phot.flux.density" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="double" unit="Jy" value="3631"/>
  <PARAM name="softeningParameter" ucd="phot.calib" utype="photDM:AsinhZeroPoint.softeningParameter" datatype="double" unit="" value="1.4e-10"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="AB"/>
</GROUP>

<!-- linear calibration of the flux relative to f0 (maggies), directly to Jy -->
<GROUP name="PHOTCAL" ID="phot_sys-u-lin" ucd="phot" utype="PhotDM:PhotCal">
  <FIELDref ref="psf_flux"/>
  <PARAM name="filterIdentifier" ucd="meta.id;instr.filter" utype="photDM:PhotometryFilter.identifier" datatype="char" arraysize="*" value="SLOAN/SDSS.u"/>
  <PARAM name="zeroPointType" ucd="meta.code" utype="photDM:PhotCal.zeroPoint.type" datatype="char" arraysize="*" value="LinearFlux"/>
  <PARAM name="zeroPointFlux" ucd="phot.flux.density" utype="photDM:PhotCal.zeroPoint.flux.value" datatype="double" unit="Jy" value="3631"/>
  <PARAM name="referenceMagnitude" ucd="phot.flux" utype="photDM:PhotCal.zeroPoint.referenceMagnitude.value" datatype="double" unit="" value="1"/>
  <PARAM name="magnitudeSystem" ucd="meta.code" utype="photDM:PhotCal.magnitudeSystem.type" datatype="char" arraysize="*" value="AB"/>
</GROUP>

<GROUP name="measure">
  <FIELDref ref="psf_flux"     ucd="phot.flux"/>            <!-- unit="": a fraction of f0 -->
  <FIELDref ref="psf_flux_err" ucd="stat.error;phot.flux"/>
  <FIELDref ref="psf_lup"      ucd="phot.mag"/>
  <FIELDref ref="psf_lup_err"  ucd="stat.error;phot.mag"/>
  <FIELDref ref="hjd"          ucd="time.epoch"/>
  <FIELDref ref="phot_cal_tag" ucd="meta.code.qual"/>       <!-- "1 = Calibrated, 0 = Uncalibrated" -->
  <FIELDref ref="flag1"        ucd="meta.code.qual"/>
  <FIELDref ref="flag2"        ucd="meta.code.qual"/>
</GROUP>
```

A script reads: `psf_flux` and `psf_lup` are one measurement. The `Asinh` group converts the magnitude to a flux, also
where the flux is negative; the `LinearFlux` group converts `psf_flux` directly, F = 3631 Jy · f. For the first u point
of the evidence file, a flux of −2.28815 × 10^-11 with an asinh magnitude of 24.7233, both routes give −8.31 × 10^-8 Jy
(computed by us). A Pogson magnitude does not exist for this point.

SDSS states that its standard source is "close to but not exactly the AB source (3631 Jy)", with uAB = uSDSS − 0.04
mag; the Jy values are as good as that. The time column is described as "Heliocentric Julian date (days)", with values
near 51800; the paper does not give the offset. We read them as HJD − 2400000.5 (`MJD-origin`): in the 46,170 points
we checked (the first 300 files of one archive file), the day fractions lie between 0.1 and 0.5, which with this origin
is 02:24–12:00 UT, night at Apache Point Observatory; with the origin 2400000 it would be daytime. The time scale is
not stated.

## 6 Open issues

1. The name of the coupling group (`measure`, from the Meas 1.0 class `Measure`, or `measurement`), and whether it gets
   a `utype`.
2. Roles as UCDs on the `FIELDref` (section 3.2) or as utypes built from Meas 1.0 terms.
3. A value column that holds a limit in some rows, marked by a flag.
4. The kind of an error that is not a per-measurement statistical error (e.g. a frame average, or a term shared by many
   rows).
5. The name of the `TIMEPIXR` group, and the UCD and utype of its `PARAM`.
6. A calibration that changes from row to row (a filter column), kept open by the Note (GitHub issue #6).
7. Two ancillary members of the same kind in one group (e.g. a local and a global background), each with an error: the
   pairing rule of section 3.2 does not tell their errors apart.
8. A recommended calibration among several `PHOTCAL` groups of the same `zeroPointType` for one column (section 3.3,
   "Refined calibrations"). One option is to add `meta.main` to the group's UCD (`phot;meta.main`), but a group marked
   this way must still be found by readers that know only the Note.
9. The placement of the groups. The Note defines `PHOTCAL` "following the same type of structure" as `TIMESYS` and
   `COOSYS` (Note, section 3). Its examples put the `PHOTCAL` groups at `RESOURCE` level, before the tables, and the
   columns reach them with `ref` (Note, sections 4.1 and 4.2). VOTable 1.5 allows `TIMESYS` and `COOSYS` only in
   `VOTABLE` or `RESOURCE`, and a `GROUP` also in a `TABLE` (section 9.1; schema). Its section 4.9 says that a
   `FIELDref` refers to a `FIELD` "defined elsewhere in the parent TABLE", and a `PARAMref` to a `PARAM` "defined
   elsewhere in the parent TABLE or RESOURCE"; the schema does not enforce either. We propose that groups list their
   columns with `FIELDref`: the `measure` group (section 3.2), `PHOTCAL` (sections 3.2 and 3.3) and the `TIMEPIXR`
   group (section 3.4). Read literally, such a group belongs in the `TABLE` that holds those columns, while a `PHOTCAL`
   group reached only by `ref` may stay at `RESOURCE` level. A refined calibration (section 3.3) would then sit in the
   `TABLE` and the original group outside it. Two points are open: whether these groups MUST be placed in the `TABLE`,
   and whether "the parent RESOURCE" covers a `PARAM` defined in a `TABLE` of that `RESOURCE`.
10. Connecting a value to its `PHOTCAL` group: `ref` or `FIELDref`. The Note requires the column to point to the group:
    "FIELDs (and possibly PARAMs) MUST reference the group using the VOTable ref attribute", and the group "SHOULD
    appear before the element that references it" (Note, section 3.1). This proposal also allows the group to list the
    column with `FIELDref`, "both ways are valid and add up" (section 3.2), because `ref` holds one identifier only and
    a column with several calibrations needs `FIELDref` (section 3.3). As written, a file that connects its values by
    `FIELDref` alone is valid here but breaks the Note's MUST. A client that knows only the Note then finds no
    calibration for those values, contrary to section 4. The proposal also gives no keyword for which route a writer
    uses (section 3.3, "Refined calibrations", only describes keeping `ref` on the original group), and no order for a
    group reached by `FIELDref`. Open: whether a value MUST or SHOULD keep `ref` to one of its groups, or both routes
    stay equal and the Note's MUST is relaxed.
11. The uncertainty of a calibration. PhotDM 1.1 defines `photDM:PhotCal.zeroPoint.referenceMagnitude.error` (UCD
    `stat.error;phot.mag`, default 0; section 3.4.3 and Appendix C), and `photDM:PhotCal.zeroPoint.flux.error` (UCD
    `stat.error;phot.flux.density`; Appendix C). Neither the Note nor this proposal lists them, although providers
    publish such uncertainties: Gaia DR4 gives G 25.6237 ± 0.0042 mag (`zeropt_v3.4.txt`, column `e_ZpVEG`, "VEGAMAG
    system zero point uncertainty"). In a `Pogson` group the error of the reference magnitude is in mag; in a
    `LinearFlux` group, where the reference magnitude has the unit of the value column, no text defines it. Open:
    whether these terms are added, and how a client uses them, e.g. whether it combines them with the error of each
    value.

## References

- IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1, 2023-11-22.
- VOTable Format Definition, version 1.5, IVOA Recommendation 2025-01-16.
- Units in the VO (VOUnits), version 1.1, IVOA Recommendation 2023-12-15.
- IVOA Photometry Data Model, version 1.1, IVOA Recommendation 2022-11-01.
- Measurements Data Model, version 1.0, IVOA Recommendation 2022-10-04.
- The UCD1+ controlled vocabulary, version 1.6, IVOA Endorsed Note 2024-12-18.
- Simple Spectral Access Protocol, version 1.1, IVOA Recommendation 2012-02-10.
- Definition of the Flexible Image Transport System (FITS), version 4.0, 2018.
- *Gaia Data Release 4: Classical pulsating stars, a gold mine for exploring the Milky Way in
  Space and Time*, arXiv:2612.03531 (v1), section 2.1 (zero points used for the archive magnitudes).
- ESA, *Gaia DR4 Passbands*, <https://www.cosmos.esa.int/web/gaia/dr4-passbands> (updated 2026-12-18, fetched
  2026-12-22), and its archive `gaia-dr4-passbands-20261218.zip`, files `zeropt_v3.4.txt` and `zeropt_v3.5.txt`.
- ATLAS forced photometry, *Output Description*, <https://fallingstar-data.com/forcedphot/resultdesc/> (fetched
  2026-12-20).
- Tonry, J. L., et al. 2018, *ATLAS: A High-cadence All-sky Survey System*, PASP 130, 064505,
  doi:10.1088/1538-3873/aabadf.
- *TESS Instrument Handbook*, version 0.1 (draft of 6 December 2018), MAST,
  <https://archive.stsci.edu/missions-and-data/tess>, section 6.7.1.
- Bramich, D. M., et al. 2008, *Light and Motion in SDSS Stripe 82: The Catalogues*, MNRAS 386, 887, arXiv:0801.4894,
  section 2.5 and Table 3; data at <https://das.sdss.org/value_added/stripe_82_variability/SDSS_82_public/>.
- SDSS DR17, *Measures of Flux and Magnitude*, <https://www.sdss4.org/dr17/algorithms/magnitudes/>, and *Flux
  Calibration*, <https://www.sdss4.org/dr17/algorithms/fluxcal/> (fetched 2026-12-21).
- Lupton, R. H., Gunn, J. E., Szalay, A. S. 1999, *A Modified Magnitude System that Produces Well-Behaved Magnitudes,
  Colors, and Errors Even for Low Signal-to-Noise Ratio Measurements*, AJ 118, 1406, arXiv:astro-ph/9903081.
- Rubin Observatory, Data Preview 2, tutorial 201.06, *ForcedSourceOnDiaObject table*,
  <https://dp2.lsst.io/tutorials/notebook/201/notebook-201-06.html> (fetched 2026-12-21).
- RFC 2119, Key words for use in RFCs to indicate requirement levels, 1997.

Full entries and links: [references.md](../references.md).

## Appendix A: Differences from the Note, with justification

| Section | Difference | Justification |
| --- | --- | --- |
| 3.2 | New `measure` group with roles on `FIELDref`; one measurement per group | [coupling-group.md](../discussion/coupling-group.md); [decisions.md](../discussion/decisions.md), items 17, 18, 26 |
| 3.2 | A column connected to `PHOTCAL` by `ref` or `FIELDref` | coupling-group.md, §4 |
| 3.2 | Ancillary members (background, seeing, exposure time, …) in the `measure` group; errors paired with any member | decisions, item 28 |
| 3.3, 3.5 | Only values are calibrated by `PHOTCAL`; errors through their value | decisions, item 27 |
| 3.3 | `zeroPointFlux` UCD `phot.flux.density`; any flux unit; readers keep accepting `phot.mag;arith.zp` | decisions, items 9, 10, 20 |
| 3.3 | `zeroPointType` as a word; `referenceMagnitude` with unit `mag`; `softeningParameter`; PhotDM defaults always applied | decisions, items 11, 12, 19, 21; [standards.md](../discussion/standards.md) |
| 3.3 | Utypes compared without regard to letter case | decisions, item 8 |
| 3.3 | Two calibrations for one flux: `Pogson` and `LinearFlux` | decisions, item 23; PhotDM 1.1, sections 3.4–3.7 |
| 3.3 | Refined calibrations added as new groups; `photCalIdentifier` (UC6) | decisions, item 29 |
| 3.3 | `PARAMref` allowed for calibration terms | decisions, item 30 |
| 3.4 | `TIMEPIXR`; exposure time optional | decisions, items 13, 14 |
| 3.4 | A missing `TIMEPIXR` means "not stated" (departs from the FITS default 0.5) | decisions, item 14 |
| 3.5 | New: interpretation by clients (reader's guide) | decisions, item 18 |
| 5 | Zero points in the examples: Gaia DR4 (value used for the archive magnitudes), TESS (Instrument Handbook); ATLAS time system `UNKNOWN` | decisions, items 22, 24, 25 |
