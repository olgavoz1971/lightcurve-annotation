# Which columns belong together: the coupling group

The aim: a deterministic, rule-based script, reading only the VOTable metadata and never the column names, must find which
columns belong together and what role each one plays (value, error, time, flag, limit).

Discussion note. **"The Note"** in this document is the IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1
(Nebot et al.; dated 2020-05-05 on its title page, published 2023-11-22,
<https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/>). It is the document this work extends.
The Note puts the calibration of one band into a GROUP named `PHOTCAL`; each magnitude or flux column points to it
with its `ref` attribute (the Note §3.1). Every rule below is labelled **[doc]** (from a cited document) or **[ours]**
(our pattern). Other abbreviations are explained in the [README](../README.md#terms-used-in-these-documents);
versions and links are in [references.md](../references.md).

## 1. What a script must learn

For each measured value: its error(s), its time(s), its quality flag(s), its limit (if any), and its calibration. In a
table with several bands or several kinds of measurement, the time must be coupled with its value as firmly as the error
is. It must
learn this without reading names, also for data like these (column names as the providers publish them; excerpts in
[evidence/](../evidence/README.md)):

| # | Data | Difficulty |
| --- | --- | --- |
| 1 | Gaia DR4 epoch photometry per CCD: `sm_flux`, `sm_flux_error`, `sm_flux_over_error`, `sm_mag`, `sm_obs_time`, and the same five `af_*` as arrays of up to 9; all ten listed by FIELDref, without roles, in one PHOTCAL group (the FIELDs carry no `ref` to it); flag columns `transit_acq_flags`, `ccd_acq_flags` (array), … with `meta.code.qual` | two values of each kind in one calibration; two time columns; arrays; flags per transit and per CCD |
| 2 | ASAS-SN V3: `flux`, `flux_err` (mJy), `mag`, `mag_err`, `limit` (mag), `quality` (bits), `detected` (0/1), `reference_index`. In the reference-added product (`sub_ref`), `flux_err` is the "per-exposure uncertainty; shared reference term omitted". The reference term ("shared by rows with the same reference_index") is published once per reference image in the file header, and each row selects it with `reference_index` | one value with two error parts, one per row and one shared by many rows and stored outside the columns; in `mag`, a non-detection holds the limit ("detected: magnitude; not detected: 5-sigma limit") |
| 3 | AAVSO: `mag`, `uncert`, `fainterThan` (0/1), `band` | the limit is in the value column, marked by a flag; the band changes from row to row |
| 4 | ASAS-3: `MAG_0`…`MAG_4` and `MER_0`…`MER_4` for five apertures (data file); the help page calls the errors `ERR_x`: "ERR_x are not individual photometric errors, but average for the frame" | which kind of error |
| 5 | MMT-9: magnitude in white light (`Mag`), magnitude corrected to V (`MagCalib`; the archive states "MagCalib = Mag + (B-V)*ColorTerm"), one error (`Magerr`) for both | one error serves two values with different calibrations |

## 2. Why this belongs in a light-curve annotation now

The Note's authors deferred the association of a value with its error (github.com/ivoa/TimeSeries, issue #9, 2020):
"this is not a problem unique to time series data, but to any type of data, and therefore a discussion on this topic
would need a larger context."

But the Note already relies on an association, without stating it:

- §3.2: for columns referencing a PHOTCAL group, "Clients can use any such column as a dependent variable of a time
  series"; §4.1: the error column references the same group as the magnitude. So the only way a reader can pair them is to collect the columns of one
  group and tell them apart by UCD. The Note does not say this rule, and it fails on real data: in case 1 one group
  holds two fluxes, two errors and two times; in case 5 one error belongs to two groups, which one `ref` cannot express.
- §3.2 also says, for columns referencing a TIMESYS, "Clients can use any such column as the independent variable of
  the time series". With one time per band this is ambiguous: Gaia DR4 epoch photometry has `g_obs_time`,
  `bp_obs_time` and `rp_obs_time` in one table. The provider ties each time to its band by listing it in that band's
  PHOTCAL group, so the calibration group also carries the coupling (case 1 has the same structure per CCD).
- The mechanism we propose is not specific to time series. VOTable 1.5 §4.9 already defines GROUP for "a value and its
  error"; SSA 1.1 §2.11 already uses one GROUP per model instance. We only add how the role of each member is stated.

So this is not a new topic: it makes explicit, and repairs, a rule the Note already depends on.

## 3. Building blocks the documents already give

- **GROUP for "a value and its error"** [doc] VOTable 1.5 §4.9. A GROUP may hold FIELDref, PARAM, PARAMref and other
  GROUPs, and has the attributes `name`, `ID`, `ucd`, `utype`, `ref`.
- **One GROUP per instance** [doc] SSA 1.1 §2.11: "if there are multiple instances of the data model in a container …
  multiple table FIELDs may have the same UTYPE … In this case the GROUP construct is used to separately identify the
  data model instances. Within each GROUP, the UTYPE values still uniquely identify the field of the data model."
- **Roles on the reference** [doc] VOTable 1.5 schema (`FieldRef`, `ParamRef`: `ref`, `ucd`, `utype`); §9.1 "The
  FIELDref and PARAMref elements may have a utype and ucd attribute." One FIELD may be referenced from several GROUPs.
- **Case** [doc] SSA 1.1 §2.11: "Both UTYPEs and UCDs are case-insensitive, and case should be ignored when comparing
  string values for equality."
- **A caution** [doc] SSA 1.1 §2.11: "Since multiple fields even within a single data model may share the same UCD
  value, UCDs cannot be used to uniquely identify data model fields." Inferring roles from the UCDs of whatever columns
  happen to share a group is therefore fragile. Roles should be stated on the reference.
- **Group names as a convention** [doc] VOTable 1.5 §4.10 (`primaryKey`, `foreignKey`, `order`); the Note (`PHOTCAL`).
- **Role words** [doc] UCD list 1.6 (first word = what the quantity is, App. D.2): `phot.flux…` / `phot.mag…` value;
  `stat.error…` statistical error; `stat.error.sys…` systematic error; `stat.snr…` signal-to-noise ratio; `time.epoch`
  time; `meta.code.qual` quality flag; `meta.code.error` "Limit uncertainty error flag"; `phot.mag;stat.max` upper limit.
  Meas 1.0 terms: `Measure`, `Error.statError`, `Error.sysError`, `Bounds1D`; [meas.003] at most one statistical and one
  systematic error per value.
- **Practice** (not a standard), from files the providers publish ([evidence/](../evidence/README.md)):
  - ESA, Gaia DR4 epoch photometry per CCD: the PHOTCAL group lists ten columns by plain `FIELDref` (flux, error,
    signal-to-noise ratio, magnitude and time for two kinds of CCD), without roles; the FIELDs carry no `ref`.
  - GAVO, Gaia DR2 light curves: the FIELD has `ref="phot_def"` **and** the photcal group lists it,
    `<FIELDref ref="phot" utype="adhoc:location"/>`. Both directions at once, and a role-like utype on the FIELDref.
    The meaning of `adhoc:location` is not documented; we read it as "the column this calibration is for".
    The same file carries a MIVOT block with `dmtype="ivoa:Measurement"`, `dmrole="value" ref="flux"` and
    `dmrole="statError" ref="flux_error"`: an explicit value–error pairing, by the same publisher.
  - ARI Heidelberg, Gaia DR3 light curves: PHOTCAL-like groups with `utype="timeseries:PhotometryPoint"` (a term from
    the January 2020 draft of the Note).

## 4. `ref` and `FIELDref`: both, adding up

- **The Note** §3.1: FIELDs "MUST reference the group using the VOTable ref attribute". A `ref` holds one ID, so a
  column can point to one group only.
- **VOTable 1.5** §4.9: a GROUP lists its members with `FIELDref`; a column can be listed by any number of groups.

Proposal [ours]:

1. Both are valid. A column belongs to every group that lists it with `FIELDref`, and to the group its `ref` names.
2. They add up; they must not contradict (for example, `ref` naming one PHOTCAL group and a `FIELDref` role saying it is
   the value of another PHOTCAL group is allowed only if both calibrations are meant).
3. The Note's MUST becomes: a value column MUST be connected to its PHOTCAL group(s) by `ref` or by `FIELDref`.
4. What `ref` cannot express (several calibrations per column, coupling, the TIMEPIXR group) uses `FIELDref` only.

Nobody has to give up `ref`; files that follow the Note stay valid.

## 5. Three alternatives

### A. Roles inside the PHOTCAL group, one group per value

The calibration group also does the coupling.

```xml
<GROUP name="PHOTCAL" ID="cal_mag"> <!-- calibration PARAMs -->
  <FIELDref ref="mag"     ucd="phot.mag"/>
  <FIELDref ref="mag_err" ucd="stat.error;phot.mag"/>
  <FIELDref ref="mjd"     ucd="time.epoch"/>
</GROUP>
```

- Case 1: needs two PHOTCAL groups with the same calibration copied.
- Case 2: the two error parts, the limit, the quality and the time sit in a group named PHOTCAL.
- Case 5: works (the error is listed in both PHOTCAL groups).
- One group, two jobs: "how is it calibrated" and "what belongs together".

### B. A separate coupling group with explicit roles (preferred)

- calibration: the value column is connected to its PHOTCAL group(s) (§4);
- coupling: a new group, `name="measure"` (term from Meas 1.0; the name is open), that lists the value and what
  belongs to it, **each with its role on the FIELDref**.

Rules [ours]:

1. Every FIELDref in a measure group carries its role (§6 for the vocabulary).
2. Exactly one member has the role "value"; it is connected to a PHOTCAL group.
3. Each other role occurs at most once per group (following SSA 1.1 §2.11 and Meas [meas.003]). Exception, time:
   several time members are allowed when they differ in role (`time.epoch`, `time.start`, `time.end`) or in the TIMESYS
   they reference (the same instant in several time scales). One of them may be marked as the main one with
   `meta.main`, as the Note's own example does for its time column (`ucd="time.epoch;meta.main"`, §4.1).
4. Only the value is calibrated. Its error is converted with the value's calibration, so the error need not be in a
   PHOTCAL group.
5. A column may be a member of several groups (a shared error, flag or time).
   A signal-to-noise member (`stat.snr`) is not an error; a reader may derive the error from it (`value / snr`) only
   when no error member is given.
6. Array columns in one group are paired element by element.
7. Readers: a FIELDref without a role may fall back to the FIELD's UCD, and say so (lenient reading of older files).

Examples below write the role as a UCD on the FIELDref (option B1 in §6); with utypes (B2) only the attribute changes.

**Case 1, Gaia DR4 per CCD.** One PHOTCAL group for the fluxes, and two measure groups:

```xml
<GROUP name="measure">
  <FIELDref ref="sm_flux"            ucd="phot.flux"/>
  <FIELDref ref="sm_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="sm_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="sm_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="transit_acq_flags"  ucd="meta.code.qual"/>
</GROUP>
<GROUP name="measure">     <!-- arrays: element i with element i -->
  <FIELDref ref="af_flux"            ucd="phot.flux"/>
  <FIELDref ref="af_flux_error"      ucd="stat.error;phot.flux"/>
  <FIELDref ref="af_flux_over_error" ucd="stat.snr;phot.flux"/>
  <FIELDref ref="af_obs_time"        ucd="time.epoch"/>
  <FIELDref ref="ccd_acq_flags"      ucd="meta.code.qual"/>
</GROUP>
```

Two flag columns (per transit and per CCD) for one value collide with rule 3; see open question 6.

**Case 2, ASAS-SN, reference-added flux with both error parts.** Written as a publisher would write it if the shared
reference term were given as a column (the value repeated in all rows of one reference image):

```xml
<GROUP name="measure">
  <FIELDref ref="flux"         ucd="phot.flux.density"/>               <!-- difference flux + reference flux -->
  <FIELDref ref="flux_err"     ucd="stat.error;phot.flux.density"/>    <!-- per exposure -->
  <FIELDref ref="ref_flux_err" ucd="stat.error.sys;phot.flux.density"/><!-- shared by the rows of one reference image -->
  <FIELDref ref="limit"        ucd="phot.mag;stat.max"/>
  <FIELDref ref="quality"      ucd="meta.code.qual"/>
  <FIELDref ref="bjd"          ucd="time.epoch"/>
</GROUP>
```

Whether the shared term is a systematic error in the Meas sense is open question 4. Keeping it as metadata, one value
per reference image selected by `reference_index`, needs the same mechanism as open question 8.

**Case 4, ASAS-3:** `<FIELDref ref="mer_2" ucd="stat.error.sys;phot.mag"/>`? A frame-average error is not the error of
this star, but whether it is "systematic" in the Meas sense is doubtful (open question 4).

**Case 5, MMT-9**

```xml
<GROUP name="measure">
  <FIELDref ref="mag"       ucd="phot.mag"/>             <!-- PHOTCAL "white light, zero point from V" -->
  <FIELDref ref="magerr"    ucd="stat.error;phot.mag"/>
  <FIELDref ref="mjd"       ucd="time.epoch"/>
  <FIELDref ref="flags"     ucd="meta.code.qual"/>
</GROUP>
<GROUP name="measure">
  <FIELDref ref="mag_calib" ucd="phot.mag"/>             <!-- PHOTCAL "V" -->
  <FIELDref ref="magerr"    ucd="stat.error;phot.mag"/>  <!-- the same error column, not a copy -->
  <FIELDref ref="mjd"       ucd="time.epoch"/>
  <FIELDref ref="flags"     ucd="meta.code.qual"/>
</GROUP>
```

**Coupling the time.** Three patterns occur:

- *One time per band, bands not simultaneous* (Gaia DR4 epoch photometry: `g_obs_time`, `bp_obs_time`,
  `rp_obs_time`). Each measure group has its own time member:

  ```xml
  <GROUP name="measure">
    <FIELDref ref="g_flux"       ucd="phot.flux"/>
    <FIELDref ref="g_flux_error" ucd="stat.error;phot.flux"/>
    <FIELDref ref="g_obs_time"   ucd="time.epoch"/>
  </GROUP>
  <GROUP name="measure">
    <FIELDref ref="bp_flux"       ucd="phot.flux"/>
    <FIELDref ref="bp_flux_error" ucd="stat.error;phot.flux"/>
    <FIELDref ref="bp_obs_time"   ucd="time.epoch"/>
  </GROUP>
  <!-- and the same for rp_* -->
  ```

- *One time for several simultaneous values.* Several bands measured at once, e.g. the triple-beam camera ULTRACAM
  (Dhillon et al. 2007, MNRAS 378, 825), shown as "multiple fluxes for one time stamp in three bands" in the 2018 IVOA
  draft *TimeSeries data modelling and representation*, Fig. 3 (see [references.md](../references.md)); or several
  apertures of one image (ASAS-3: one `HJD` for `MAG_0`…`MAG_4`). The time column is a member of every group (rule 5):

  ```xml
  <GROUP name="measure">
    <FIELDref ref="flux_g" ucd="phot.flux"/>
    <FIELDref ref="err_g"  ucd="stat.error;phot.flux"/>
    <FIELDref ref="mjd"    ucd="time.epoch"/>      <!-- the same column ... -->
  </GROUP>
  <GROUP name="measure">
    <FIELDref ref="flux_r" ucd="phot.flux"/>
    <FIELDref ref="err_r"  ucd="stat.error;phot.flux"/>
    <FIELDref ref="mjd"    ucd="time.epoch"/>      <!-- ... in each group -->
  </GROUP>
  ```

- *Several time columns for one value* (rule 3, exception). The same instant in several forms: ASAS-SN V3 `bjd`
  "BJD_TDB at mid-exposure", `jd` "JD (UTC) at mid-exposure" and `ut_date` "UT date/time string of the image"; FRAM
  `mjd` "Modified Julian Date of the exposure" and `time` "UTC date and time of the exposure"; MMT-9 `Date`, `Time`
  and `MJD`. Or different moments of one exposure (`time.start`, `time.end`).

  ```xml
  <GROUP name="measure">
    <FIELDref ref="flux" ucd="phot.flux.density"/>
    <FIELDref ref="bjd"  ucd="time.epoch;meta.main"/>  <!-- its FIELD refers to a TIMESYS: TDB, BARYCENTER -->
    <FIELDref ref="jd"   ucd="time.epoch"/>            <!-- its FIELD refers to a TIMESYS: UTC -->
  </GROUP>
  ```

  A string time such as `ut_date` has no TIMESYS of its own in these files; a rule-based reader can only treat it as
  a further form of the main time, so it is best left out of the group or given its own TIMESYS.

Cost of B: one new group name. Readers that know only the Note ignore the new group and lose nothing they have today.

### C. Coupling groups nested inside the PHOTCAL group

```xml
<GROUP name="PHOTCAL" ID="cal_G"> <!-- calibration PARAMs -->
  <GROUP name="measure"> <!-- sm_flux, sm_flux_error, sm_obs_time, ... with roles --> </GROUP>
  <GROUP name="measure"> <!-- af_flux, af_flux_error, af_obs_time, ... with roles --> </GROUP>
</GROUP>
```

- Allowed by VOTable 1.5 §4.9 (GROUPs in GROUPs) [doc]. The calibration is stated once (case 1 works).
- Case 5 works.
- One column with several calibrations: its measure group must be nested in each PHOTCAL group, so it is written more
  than once. The time and the flags again live inside "PHOTCAL".

## 6. How the role is written

| | B1: `ucd` on the FIELDref | B2: `utype` on the FIELDref |
| --- | --- | --- |
| Vocabulary | UCD list 1.6, an existing controlled vocabulary | Meas 1.0 terms (e.g. `…Measure`, `…Error.statError`); needs an agreed prefix and list |
| Precedent | VOTable §9.1 allows it | VOTable §9.1; GAVO `utype="adhoc:location"` (§3); SSA §2.11 (utypes unique within a group) |
| Weakness | UCDs describe quantities, not roles: "value" is not a UCD word, it is inferred from `phot.*` | new strings; three prefixes already in published files for photometry (PhotDM; `timeseries:` at ARI; `adhoc:` at GAVO, §3) |
| Case rule | case-insensitive (SSA §2.11) | case-insensitive (SSA §2.11) |

## 7. Comparison

| | A | B | C |
| --- | --- | --- | --- |
| Two values, one calibration (case 1) | calibration copied | yes | yes |
| Two error parts, a limit and a flag for one value (case 2) | yes, inside PHOTCAL | yes | yes, inside PHOTCAL |
| One error for two values (case 5) | yes | yes | yes |
| One value, several calibrations | yes | yes | group copied |
| Explicit roles | yes | yes | yes |
| New concept | none | one group name | one group name |
| Calibration and coupling separate | no | yes | partly |

## 8. Open questions

1. **Group name:** `measure` (Meas 1.0 class `Measure`), `measurement` (the term GAVO uses in its MIVOT annotation of Gaia DR2
   light curves, `ivoa:Measurement`, §3), or something else? Does the group also get a `utype`?
2. **Role attribute and words:** B1 (UCD) or B2 (utype), §6.
3. **A magnitude computed from a flux** (Gaia `sm_mag` from `sm_flux`): its own group with the same error, or a second
   value in the flux group? Meas has one value per Measure, so its own group fits better.
4. **Kind of error.** ASAS-3: a frame-average error instead of a per-star error. ASAS-SN `sub_ref`: a per-exposure
   error plus a reference term shared by all rows of one reference image. `stat.error.sys` (Meas `Error.sysError`) is the
   nearest existing word for the shared term; for the frame average it is doubtful. Is the description enough?
5. **A value column that holds a limit in some rows** (ASAS-SN `mag`, AAVSO `mag` with `fainterThan`): the group can say
   "this flag belongs to this value", but no document says "flag value 1 = this row is a limit". `meta.code.error`
   covers both limit and uncertainty flags in VizieR ([standards.md](standards.md), D).
6. **Several flags of one kind for one value** (Gaia: per transit and per CCD): allow more than one `meta.code.qual`
   member, as an exception to rule 3?
7. **Time in the measure group:** the exception to rule 3 (several time members) and the use of `meta.main` need
   agreement. The TIMEPIXR group ([decisions.md](decisions.md), item 14) could become a PARAM of the measure group, or
   stay a separate group around the time column; with several time members, a PARAM in the measure group would not say
   which of them it describes.
8. **Calibration changing from row to row** (AAVSO `band`; the same mechanism would select the ASAS-SN reference
   error by `reference_index`; the Note's issue #6, still open): one TABLE per band, as the
   Note does, or a column whose values are IDs of PHOTCAL groups (proposed in issue #6)?
