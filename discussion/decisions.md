# Positions reached so far

The aim: a deterministic, rule-based script, reading only the VOTable metadata and never the column names, must find the role
of each column (value, error, time, flag, limit), pair values with their errors, times and flags, convert fluxes and
magnitudes into calibrated values, and interpret the time stamps.

Positions for discussion, not final decisions. **"The Note"** in this document is the IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1
(Nebot et al.; dated 2020-05-05 on its title page, published 2023-11-22,
<https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/>). It is the document this work extends.
Other abbreviations are explained in the [README](../README.md#terms-used-in-these-documents). Section numbers
refer to the versions in [references.md](../references.md).

## Working rules

1. **Sources:** only IVOA documents, other standards (FITS) and archive data.
2. **No "archive X annotates wrongly".** Archive cases show the variety of real data. For each case we show how such
   data would be annotated correctly.
3. **Every rule is labelled** either "from document X §Y" or "our pattern".
4. **Positions of data centres and earlier authors** (for example CDS, VizieR practice, the authors of the Note) are
   reported with their sources. Where we propose otherwise, we say so and why.
5. **Every source is read with its date.** IVOA standards evolve: a position from 2018 or 2020 may refer to drafts that
   later Recommendations replaced (for example the VO-DML mapping syntax → MIVOT 1.0, 2023; STC 2.0 drafts → Meas and
   Coords 1.0, 2022; PhotDM 1.0 → 1.1, 2022; VOTable 1.4 → 1.5, 2025). We cite the date and say whether the context has
   changed since.
6. **Errors found in standards** (for example in PhotDM 1.1) are noted only to make better decisions. Correcting those
   documents is not the goal of this work.

## Photometric calibration

7. **Magnitude system values:** keep the Note's words (`Vega`, `AB`; `ST` only if a use case appears). Remark that
   PhotDM 1.1 uses other words: VO-DML enumeration `TypeOfMagSystem` = `VEGAmag`, `ABmag`, `STmag`; Table 4 lists
   VegaMag, ABMag, STMag; Appendix C gives the default "VegaMag". The SVO Filter Profile Service writes `Vega`
   ([evidence/svo_fps_2MASS.H_20261220.vot](../evidence/svo_fps_2MASS.H_20261220.vot)).
8. **UTypes:** PhotDM 1.1 Appendix C (the UType table of the REC) is the source. Readers compare utypes without regard
   to letter case. VOTable 1.5 §4.6: utypes are opaque strings, case-folded only where a standard says so. SSA 1.1 §2.11
   is such a standard: "Both UTYPEs and UCDs are case-insensitive, and case should be ignored when comparing string
   values for equality." In use are
   `PhotDM:`, `photDM:`, `photdm:`, and also differences inside the name (SVO: `photdm:PhotCal.ZeroPoint.type`;
   Appendix C: `photdm:PhotCal.zeroPoint.type`).
9. **The UCD and the utype of a PARAM must describe the same quantity. To be highlighted.** The first word of a UCD is
   "what matters the most to describe a quantity" (UCD list 1.6, App. D.2). So:
   - zero-point flux: `phot.flux.density` (optionally `;arith.zp`), as in PhotDM 1.1 App. C; not `phot.mag;arith.zp`
     (the Note §3.1);
   - reference value for Pogson and asinh zero points: `phot.mag` (optionally `;arith.zp`), as in PhotDM App. C;
   - reference value for a linear zero point: the kind of the value column, for example `phot.flux;arith.zp`.

   A UCD whose first word contradicts the utype and the unit is an error. PhotDM 1.1's own 2MASS example (App. D)
   contradicts its App. C; the SVO Filter Profile Service today writes `phot.flux.density` with the utype
   `photdm:PhotCal.zeroPoint.flux.value`.
10. **PhotDM does not restrict the zero-point flux to Jy.** `ZeroPoint.flux` is of type `Phot:Flux`, which has its own
   `ucd` and `unitexpression` (VO-DML); App. C gives `Jy` and `phot.flux.density` as defaults only; §3.4.1 leaves "the
   characterization of the type of flux to the units". A zero point in electron/s is a non-default PhotDM value. In
   VOTable the PARAM's `unit` and `ucd` carry it.
11. **Zero-point type as a word:** `Pogson`, `Asinh`, `LinearFlux` (PhotDM 1.1 §3.4.4, Table 2, and the class names).
   PhotDM also has integer forms (App. C: int, default 0; VO-DML: ivoa:integer {0=Pogson, 1=Asinh, 2=Linear}); readers
   should accept 0, 1, 2 too. SVO writes `ZeroPointType` = `Pogson` as a string.
12. **A unit on the reference value of the zero point:** `mag` for Pogson and asinh (VOUnits 1.1: "The VOUnits symbol
    for magnitudes is mag"); for a linear zero point, the unit of the value column (PhotDM §3.7.1: "the measurement of
    reference"). Mention PhotDM §3.4.2, which calls the reference magnitude "a dimensionless variable".
    For a dimensionless value column (for example SDSS maggies, f/f0) and its linear reference value: writers use
    `unit=""`, readers accept `""` and `"1"` as the same, and a missing `unit` attribute means "not declared" (no
    conversion). VOUnits 1.1 contradicts itself here: §2.2 "the empty string is not a valid units string – in
    particular, it is not taken to indicate a dimensionless quantity" and "The string '1' may be used to represent a
    dimensionless quantity"; §2.8 "If there is no unit associated with a quantity … data providers should indicate this
    with an empty string". `""` is unambiguous only inside a calibration group, because §2.8 also uses it for
    character strings.

## Time

13. **Exposure is never required.** The Note does not mention exposure. Exposures may differ from point to point. If
    given: a column, or a PARAM when constant, with the UCD `time.duration;obs.exposure` (ObsCore 1.1 `t_exptime`; SSA
    1.1 `Char.TimeAxis.Coverage.Support.Extent`).
14. **`TIMEPIXR`, from FITS 4.0 §9.4.2:** "the position within the pixel, from 0.0 to 1.0, to which the time-stamp
    refers". Optional. Valid for any exposure length, because it is a fraction. `TIMEDEL` (a fixed bin width) is not
    taken over.
    - Writers SHOULD give the middle of the exposure and say so with `TIMEPIXR="0.5"`.
    - A missing `TIMEPIXR` means "not stated". A reader may assume 0.5, but must say so. This departs on purpose from
      the FITS default 0.5: many existing light curves do not use the middle.
    - Placement: a small GROUP around the time column with `<PARAM name="TIMEPIXR">`, following the pattern of VOTable
      1.5 §4.9 (a PARAM in a GROUP describes the FIELDs it references: the radio frequency example).
    - Example: ASAS-3. The archive gives an HJD and does not say which moment. **[ours]** Our timing comparison with
      SuperWASP indicates the start of the 180 s exposure, 90 s from the middle.
    - Evidence of variety: ATLAS forced photometry, "Modified Julian date of the start of the exposure (all exposures
      are 30s)" (<https://fallingstar-data.com/forcedphot/resultdesc/>); ASAS-SN V3, "BJD_TDB at mid-exposure" (file
      header); SuperWASP, column `TMID` (provider's name); NGTS: the release says only "HJD (UTC)", the middle is
      **[ours]**, inferred from MJD-OBS and MJD-END in the original file headers; FITS 4.0 Table 35 on `DATE-OBS`: "Keyword value was not restricted to mean the
      start time of an observation, and has historically also been used to indicate some form of mean observing date
      and time."

## Coupling

15. **Roles on FIELDref/PARAMref:** we propose what we consider the better solution, explain why, and cite both what
    VOTable says (§4.9; §9.1: "The FIELDref and PARAMref elements may have a utype and ucd attribute") and what the Note
    says (§3.1: FIELDs "MUST reference the group using the VOTable ref attribute"), including where they disagree.
    Alternatives: [coupling-group.md](coupling-group.md).
16. **Background from the Note's own history** (<https://github.com/ivoa/TimeSeries>, issues of 2020):
    - #9: the association of a value with its error was deferred, "a discussion on this topic would need a larger
      context". Our answer: [coupling-group.md](coupling-group.md), §2.
    - #5: the origin of filter metadata (archive or curator) was deferred for the same reason. This is our case of a
      zero point added by the publisher.
    - #8: reserved PARAM names were preferred over utypes: "when you define two ways to express the same thing, in the
      end both won't work reliably".
    - #36: a controlled vocabulary for the magnitude system was asked for and not done (item 7).
    - #4: a new VOTable element (FILTERSYS) found "no consensus". Hence no new elements or attributes here either.
    - #6: one table with a filter column (calibration per row) is still open ([coupling-group.md](coupling-group.md),
      open question 8).
