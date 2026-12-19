# Which columns belong together: the coupling group

Discussion note. Every rule is labelled **[doc]** (from a cited document) or **[ours]** (our pattern). Versions:
[references.md](../references.md).

## 1. What a script must learn

For each measured value: its error(s), its time, its quality flag(s), its limit (if any), and its calibration. It must
learn this without reading names, also for data like these:

| # | Data | Difficulty |
| --- | --- | --- |
| 1 | MMT-9: magnitude in white light (`Mag`), magnitude corrected to V (`MagCalib`), one error (`Magerr`) for both | one error serves two values with different calibrations |
| 2 | ASAS-SN V3: `flux`, `flux_err` (mJy), `mag`, `mag_err`, `limit` (mag), `quality` (bits), `detected` (0/1); a difference flux and a total flux share the error of the difference image, the limit and the quality when both are published in one table | limit, quality and error serve two fluxes; in `mag`, a non-detection holds the limit ("detected: magnitude; not detected: 5-sigma limit") |
| 3 | Gaia DR4 epoch photometry per CCD: `sm_flux`, `sm_flux_error`, `sm_flux_over_error`, `sm_mag`, `sm_obs_time`, and the same five `af_*` as arrays of up to 9; all ten in one calibration group; flag columns `transit_acq_flags`, `ccd_acq_flags` (array), … with `meta.code.qual` | two values of each kind in one calibration; two time columns; arrays; flags per transit and per CCD |
| 4 | AAVSO: `mag`, `uncert`, `fainterThan` (0/1) | the limit is in the value column, marked by a flag |
| 5 | ASAS-3: `MAG_x`, `ERR_x` for five apertures; "ERR_x are not individual photometric errors, but average for the frame" | which kind of error |

## 2. Building blocks the documents already give

- **GROUP for "a value and its error"** [doc] VOTable 1.5 §4.9. A GROUP may hold FIELDref, PARAM, PARAMref and other
  GROUPs, and has the attributes `name`, `ID`, `ucd`, `utype`, `ref`.
- **Roles on the reference** [doc] VOTable 1.5 schema (`FieldRef`, `ParamRef`: `ref`, `ucd`, `utype`); §9.1. One FIELD
  may be referenced from several GROUPs.
- **Group names as a convention** [doc] VOTable 1.5 §4.10 (`primaryKey`, `foreignKey`, `order`); the Note (`PHOTCAL`).
- **Role words from the UCD list** [doc] UCD list 1.6; the first word says what the quantity is (App. D.2):
  `phot.flux…` / `phot.mag…` value; `stat.error…` statistical error; `stat.error.sys…` systematic error; `stat.snr…`
  signal-to-noise ratio; `time.epoch` time; `meta.code.qual` quality flag; `meta.code.error` "Limit uncertainty error
  flag"; `phot.mag;stat.max` upper limit.
- **Terms from Meas 1.0** [doc, terms only] `Measure`, `Error.statError`, `Error.sysError`, `Bounds1D`. [meas.003]: at
  most one statistical and one systematic error per value.
- **Practice** (not a standard): DaCHS writes `<FIELDref ref="phot" utype="adhoc:location"/>` inside its photcal
  group. `adhoc:location` is not explained in the DaCHS reference manual; we take it to mark the dependent variable.

## 3. Three alternatives

### A. Roles inside the PHOTCAL group, one group per value

The calibration group also does the coupling. Every FIELDref gets a role.

```xml
<GROUP name="PHOTCAL" ID="cal_mag"> <!-- calibration PARAMs -->
  <FIELDref ref="mag"     ucd="phot.mag"/>
  <FIELDref ref="mag_err" ucd="stat.error;phot.mag"/>
  <FIELDref ref="mjd"     ucd="time.epoch"/>
</GROUP>
```

- Case 1: works (the error is listed in both PHOTCAL groups).
- Case 3: needs two PHOTCAL groups with the same calibration copied, one for `sm_*` and one for `af_*`.
- Case 2: the limit, the quality and the time are not photometric calibration, but they would sit in a group named
  PHOTCAL.
- One group, two jobs: "how is it calibrated" and "what belongs together".

### B. A separate coupling group; the calibration stays on the value column (preferred)

Two independent things:

- calibration: the value column is referenced from (or `ref`s) its PHOTCAL group, as in the Note; possibly from
  several (one column, several calibrations);
- coupling: a new group, `name="measure"` (term from Meas 1.0; the name is open), that lists the value and what
  belongs to it.

Rules [ours]:

1. Exactly one member is the value: first UCD word `phot.flux…` or `phot.mag…`, and it is in a PHOTCAL group.
2. The roles of the other members come from their first UCD word (list in §2). A `ucd` on the FIELDref, if present,
   overrides the FIELD's UCD inside this group.
3. Only the value is calibrated. Its error is converted with the value's calibration, so the error need not be in a
   PHOTCAL group.
4. A column may be a member of several groups (a shared error, flag or time).
5. Array columns in one group are paired element by element.

**Case 1, MMT-9**

```xml
<GROUP name="measure">
  <FIELDref ref="mag"/>        <!-- phot.mag; in the PHOTCAL group "white light, zero point from V" -->
  <FIELDref ref="magerr"/>     <!-- stat.error;phot.mag -->
  <FIELDref ref="mjd"/>        <!-- time.epoch -->
  <FIELDref ref="flags"/>      <!-- meta.code.qual -->
</GROUP>
<GROUP name="measure">
  <FIELDref ref="mag_calib"/>  <!-- in the PHOTCAL group "V" -->
  <FIELDref ref="magerr"/>     <!-- the same error column, not a copy -->
  <FIELDref ref="mjd"/>
  <FIELDref ref="flags"/>
</GROUP>
```

**Case 2, ASAS-SN, difference flux and total flux in one table**

```xml
<GROUP name="measure">
  <FIELDref ref="flux_diff"/>        <!-- phot.flux.density, mJy -->
  <FIELDref ref="flux_diff_err"/>    <!-- stat.error;phot.flux.density -->
  <FIELDref ref="limit"/>            <!-- phot.mag;stat.max -->
  <FIELDref ref="quality"/>          <!-- meta.code.qual -->
  <FIELDref ref="bjd"/>              <!-- time.epoch -->
</GROUP>
<GROUP name="measure">
  <FIELDref ref="flux_total"/>       <!-- difference flux + reference flux -->
  <FIELDref ref="flux_diff_err"/>    <!-- the same error column -->
  <FIELDref ref="limit"/>
  <FIELDref ref="quality"/>
  <FIELDref ref="bjd"/>
</GROUP>
```

**Case 3, Gaia DR4 per CCD.** One PHOTCAL group for the fluxes (the magnitudes have their own calibration), and two
measure groups:

```xml
<GROUP name="measure">
  <FIELDref ref="sm_flux"/>  <FIELDref ref="sm_flux_error"/>  <FIELDref ref="sm_flux_over_error"/>
  <FIELDref ref="sm_obs_time"/>  <FIELDref ref="transit_acq_flags"/>  <FIELDref ref="transit_proc_flags"/>
</GROUP>
<GROUP name="measure">     <!-- arrays: element i with element i -->
  <FIELDref ref="af_flux"/>  <FIELDref ref="af_flux_error"/>  <FIELDref ref="af_flux_over_error"/>
  <FIELDref ref="af_obs_time"/>  <FIELDref ref="transit_acq_flags"/>  <FIELDref ref="ccd_acq_flags"/>
</GROUP>
```

`sm_mag` and `af_mag`: two more groups, or members of the flux groups (open question 3).

**Case 5, ASAS-3:** `<FIELDref ref="err_2" ucd="stat.error.sys;phot.mag"/>`? A frame-average error is not the error of
this star, but whether it is "systematic" in the Meas sense is doubtful (open question 4).

Cost of B: one new group name. Readers that know only the Note ignore the new group and lose nothing they have today.

### C. Coupling groups nested inside the PHOTCAL group

```xml
<GROUP name="PHOTCAL" ID="cal_G"> <!-- calibration PARAMs -->
  <GROUP name="measure"> <!-- sm_flux, sm_flux_error, sm_obs_time, ... --> </GROUP>
  <GROUP name="measure"> <!-- af_flux, af_flux_error, af_obs_time, ... --> </GROUP>
</GROUP>
```

- Allowed by VOTable 1.5 §4.9 (GROUPs in GROUPs) [doc]. The calibration is inherited from the enclosing group and
  stated once (case 3 works).
- Case 1 works (the error is referenced from both nested groups).
- One column with several calibrations: its measure group must be nested in each PHOTCAL group, so it is written more
  than once. The time and the flags again live inside "PHOTCAL".

## 4. Comparison

| | A | B | C |
| --- | --- | --- | --- |
| One error for two values (case 1) | yes | yes | yes |
| Flags and limits shared by two values (case 2) | yes, inside PHOTCAL | yes | yes, inside PHOTCAL |
| Two values, one calibration (case 3) | calibration copied | yes | yes |
| One value, several calibrations | yes | yes | group copied |
| New concept | none | one group name | one group name |
| Calibration and coupling separate | no | yes | partly |

## 5. Open questions

1. **Group name:** `measure` (Meas 1.0 class `Measure`), `measurement` (the term GAVO uses in its MIVOT annotation,
   `ivoa:Measurement`), or something else? Does the group also get a `utype`, and from which model?
2. **Role words:** UCDs (an existing vocabulary, already on most FIELDs), or utypes built from Meas terms (would need an
   agreed prefix)? Preference: UCDs, with an optional `ucd` on the FIELDref to override.
3. **A magnitude computed from a flux** (Gaia `sm_mag` from `sm_flux`): a second value in the same group, or its own
   group with the same error? Meas has one value per Measure, so its own group fits better.
4. **Kind of error** (ASAS-3 frame average; ASAS-SN "shared reference term omitted"): `stat.error.sys` exists, but these
   are not systematic errors in the Meas sense. Is the description enough?
5. **A value column that holds a limit in some rows** (ASAS-SN `mag`, AAVSO `mag` with `fainterThan`): the group can say
   "this flag belongs to this value", but no document says "flag value 1 = this row is a limit". `meta.code.error` covers
   both limit and uncertainty flags in VizieR ([standards.md](standards.md), D). This may need one more rule, or the
   recommendation to put limits in their own column.
6. **Time in the measure group:** needed for Gaia DR4. The `TIMEPIXR` group ([decisions.md](decisions.md), item 12)
   could become a PARAM of the same group, or stay a separate group around the time column.
