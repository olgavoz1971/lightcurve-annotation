# What the existing standards already give

The aim: a deterministic, rule-based script, reading only the VOTable metadata and never the column names, must find the role
of each column (value, error, time, flag, limit), pair values with their errors, times and flags, convert fluxes and
magnitudes into calibrated values, and interpret the time stamps.

Working notes. **"The Note"** in this document is the IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1
(Nebot et al.; dated 2020-05-05 on its title page, published 2023-11-22,
<https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/>). It is the document this work extends.
Other abbreviations (PhotDM, Meas, UCD, utype, VO-DML, App. C) are explained in the
[README](../README.md#terms-used-in-these-documents); versions and links are in [references.md](../references.md).
"Our pattern" marks a use that no cited document prescribes.

## A. Coupling (value, error, time, flag)

- **VOTable 1.5 §4.9:** "The GROUP element is used to group together a set of FIELDs and PARAMs which are logically
  connected, like a value and its error." The example is a GROUP with two FIELDrefs and no roles. A GROUP may carry
  `name`, `ID`, `ucd`, `utype`, `ref`, and may contain "any mixture of FIELDreferences, PARAMeters, PARAMreferences and
  other GROUPs". So a coupling GROUP is plain VOTable. **What is missing is only the role of each member.**
- **VOTable 1.5 schema**, complexTypes `FieldRef` and `ParamRef`: attributes `ref` (required), `ucd`, `utype`. §9.1:
  "The FIELDref and PARAMref elements may have a utype and ucd attribute." So a role can sit on the reference inside a
  group, without changing the FIELD. One FIELD can have different roles in different groups.
- **VOTable 1.5 §4.10:** group names as "a simple naming convention" (`primaryKey`, `foreignKey`, `order`). The Note follows
  this pattern: it puts the calibration of one band (filter, zero point, magnitude system) into a GROUP with
  `name="PHOTCAL"` (the Note §3.1), and every magnitude or flux column points to that group with its `ref` attribute.
- **Meas 1.0 §4.1–4.2, §5:** terms to borrow: `Measure` (a value with its errors), `Error.statError`,
  `Error.sysError`; uncertainty shapes `Symmetrical`, `Asymmetrical1D` (plus/minus), `Bounds1D` (loLimit/hiLimit).
  Requirement [meas.003]: "A value must not be associated with more than one each of statistical and systematic
  errors." Nothing forbids one error serving two values.
- **A signal-to-noise ratio is not an error in Meas 1.0.** Its uncertainties are extents around the value, in the
  value's unit (§5.1–5.2), and Meas has no relative-error type. UCD list 1.6 also separates `stat.snr` ("Signal to noise
  ratio") from `stat.error`. So a value with `flux_error` and `flux_over_error` (Gaia DR4, "SM flux divided by its
  error") has one statistical error, and [meas.003] holds. Treating the ratio as a member of the value's group, with
  `error = value / snr`, is our pattern.
- **Meas 1.0 §4.1.1:** the UCD of a Measure should name the bare quantity: "phot.mag" is preferred over
  "phot.mag;em.IR.J".
- **UCD list 1.6:** `stat.error.sys` (systematic error) exists next to `stat.error`.

## B. Photometric calibration: the Note, the PhotDM text and the PhotDM VO-DML

| Item | Note 0.1 §3.1 | PhotDM 1.1 text, App. C (UType table) | PhotDM 1.1 VO-DML |
| --- | --- | --- | --- |
| Group utype / prefix | `PhotDM:PhotCal` | `photdm:` in App. C; `photDM:` in App. D | `Phot:` |
| Reference magnitude | not in the Note | `photdm:PhotCal.zeroPoint.referenceMagnitude.value` (UCD `phot.mag`, default 0.0) | vodml-id `ZeroPoint.referenceMagnitudeValue` |
| Zero-point flux UCD | `phot.mag;arith.zp` | `phot.flux.density` (default; `Flux.ucd` is an attribute) | `Flux.ucd`, `Flux.unitexpression` |
| Reference magnitude unit | — | §3.4.2: "a dimensionless variable" | ivoa:real |
| Magnitude system values | `Vega`, `AB` | Table 4: VegaMag, ABMag, STMag; App. C default "VegaMag"; App. D `VEGAmag` | enumeration `VEGAmag`, `ABmag`, `STmag` |
| Filter identifier UCD | `meta.id;instr.filter` | `meta.ref.ivoid` | — |
| Asinh class | — | `AsinhZeroPoint` | `AsinhZeropoint` |
| Linear reference default | — | §3.7.1: 1 | — |
| Zero-point type | — | `photdm:PhotCal.zeroPoint.type`, int, default 0; §3.4.4 Table 2: Pogson 0, Asinh 1, LinearFlux 2 | ivoa:integer {0=Pogson, 1=Asinh, 2=Linear} |

Further inside PhotDM 1.1: the MIVOT example writes `ZeroPoint.type` as `ivoa:string` `"Pogson"`; the UType example in
App. D writes `zptype` with `datatype="float"`.

**Practice: the SVO Filter Profile Service writes the zero-point type as a word.** For every filter it serves, e.g.
2MASS H ([evidence/svo_fps_2MASS.H_20261220.vot](../evidence/svo_fps_2MASS.H_20261220.vot)):

```xml
<PARAM name="ZeroPointType" value="Pogson" ucd="meta.code" utype="photdm:PhotCal.ZeroPoint.type" datatype="char" arraysize="*"/>
```

SVO FPS is the main VO service for filter and calibration metadata. The Note's `filterIdentifier` syntax,
"Facility/Subcategory.Band" (§3.1, e.g. `GAIA/GAIA2.G`), is the SVO FPS identifier form, although the Note does not
name SVO. So the published practice for the type is the word (`Pogson`), as in PhotDM's own
MIVOT example and in the Table 2 names, while App. C and the VO-DML define an integer. A word is also
self-explanatory in the file. (Note also the letter case in SVO's utype, `ZeroPoint.type`, against App. C `zeroPoint.type`: see decisions,
item 8.)

**The UType names and the VO-DML ids differ by design.** UTypes (App. C) are for VOTable attributes; VO-DML ids are
for MIVOT. For `utype` attributes, App. C is the list to use.

**PhotDM does not restrict the zero-point flux to Jy or to `phot.flux.density`.** In the VO-DML, `ZeroPoint.flux` is
of type `Phot:Flux` with the attributes `Flux.ucd` ("specifies the nature of the flux"), `Flux.unitexpression` ("the
flux unit") and `Flux.value`. App. C gives `Jy` and `phot.flux.density` as defaults. §3.4.1: "The flux could be
expressed as fλ or fν, leaving the characterization of the type of flux to the units in which this quantity is
expressed."

## C. Time

- **VOTable 1.5 §3.5 TIMESYS:** `timeorigin`, `timescale` and `refposition` (both vocabularies include `UNKNOWN`).
  Nothing about the exposure. "If a FIELD or PARAM represents a time-like quantity but does not reference a TIMESYS
  element, then no assertion is made about its time system."
- **The light-curve Note** does not mention exposure, duration or integration.

What the documents say about the exposure:

| Document | Moment within the exposure | Length of the exposure |
| --- | --- | --- |
| SSA 1.1 | `Char.TimeAxis.Coverage.Location.Value`, UCD `time.epoch`, "Midpoint of exposure"; `…Bounds.Start` `time.start;obs.exposure`; `…Bounds.Stop` `time.end;obs.exposure` | `…Bounds.Extent` `time.duration`, "Total elapsed exposure time"; `…Support.Extent` `time.duration;obs.exposure`, "Effective exposure time" |
| Spectrum DM 1.2 | `Char.TimeAxis.Coverage.Location.Value`, FITS `TMID`, `time.epoch`, "Exposure midpoint" | |
| ObsCore 1.1 | `t_min` `time.start;obs.exposure`; `t_max` `time.end;obs.exposure`; no midpoint | `t_exptime` `time.duration;obs.exposure` |
| FITS 4.0 §9.4.2 | `TIMEPIXR` [default 0.5]: "the position within the pixel, from 0.0 to 1.0, to which the time-stamp refers"; with `TIMEDEL`, the time resolution; for tables | §9.5: `XPOSURE` (effective), `TELAPSE` (elapsed) |
| FITS 4.0 §9.4.3 | — | `TIMSYER` absolute time error, `TIMRDER` relative time error; column forms `TCSYn`, `TCRDn` (Table 22) |
| VOTable 1.5 TIMESYS; TIMESYS Note 1.1 | nothing | nothing |

FITS 4.0 Table 35, on `DATE-OBS`: "Keyword value was not restricted to mean the start time of an observation, and has
historically also been used to indicate some form of mean observing date and time. To avoid ambiguity use DATE-BEG
instead."

UCDs give only part of the answer: `time.start;obs.exposure` and `time.end;obs.exposure` are in SSA and ObsCore, but the
midpoint is plain `time.epoch`, which cannot be told from "moment not stated". `time.epoch;obs.exposure` for the
midpoint is in no document we found; it would be our pattern.

## D. Quality and limits

- **UCD list 1.6:** `meta.code.qual` "Quality, precision, reliability flag or code"; `meta.code.error` "Limit uncertainty
  error flag"; `stat.max` "Maximum or upper limit" and `stat.min` "Minimum or lowest limit" (secondary only). One line
  each, no usage rules.
- **Practice (VizieR, not a standard),** GCVS `B/gcvs/gcvs_cat`
  ([evidence/vizier_B_gcvs_gcvs_cat_1row_20261219.vot](../evidence/vizier_B_gcvs_gcvs_cat_1row_20261219.vot)): the same
  UCD `meta.code.error` is given to the limit flags `l_magMax`, `l_Min1`, `l_Period` (old UCD1 `CODE_LIMIT`, `<` or
  `>`) and to the uncertainty flags `u_magMax`, `u_Epoch`, `u_Period` (old UCD1 `CODE_ERROR`, `:`). Which value a flag
  qualifies is shown by the name only, sometimes with a secondary UCD (`meta.code.error;time.period`). So
  `meta.code.error` alone tells a script neither "this is an upper limit" nor which column it belongs to.
- **Meas `Bounds1D`** (loLimit/hiLimit) is the model term for an interval. Both limits have multiplicity 1 (§5.6), so a
  one-sided limit does not fit it directly.
- **VOTable 1.5 §4.7, VALUES/OPTION:** an OPTION has a `name` and a `value`, so it could list the meanings of flag values.
  Using OPTION for the meanings of flag values would be our pattern: VOTable describes OPTION as a "special value".
- **VOTable 1.5 §4.8, INFO:** "explanations about choices made by the data processing system". Using it for "rows left
  out by the publisher" is our pattern; the names would need agreement.
