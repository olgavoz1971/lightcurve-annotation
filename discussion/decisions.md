# Decisions and their reasons

The aim: a deterministic, rule-based script, reading only the VOTable metadata and never the column names, must find the role
of each column (value, error, time, flag, limit), pair values with their errors, times and flags, convert fluxes and
magnitudes into calibrated values, and interpret the time stamps.

This document records the decisions behind the proposal
[Light curve annotation](../proposal/light-curve-annotation.md), with their reasons and sources. The proposal holds
the resulting text; its Appendix A points to the items here. Item numbers are kept stable; later decisions are added at
the end. **"The Note"** in this document is the IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1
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
    1.1 `Char.TimeAxis.Coverage.Support.Extent`). A constant exposure is written as a PARAM named `t_exptime`, the
    ObsCore name, rather than a name of our own (proposal, section 5.4).
14. **`TIMEPIXR`, from FITS 4.0 §9.4.2:** "the position within the pixel, from 0.0 to 1.0, to which the time-stamp
    refers". Optional. Valid for any exposure length, because it is a fraction. `TIMEDEL` (a fixed bin width) is not
    taken over.
    - Writers SHOULD give the middle of the exposure and say so with `TIMEPIXR="0.5"`.
    - A missing `TIMEPIXR` means "not stated". A reader may assume 0.5, but must say so. This departs on purpose from
      the FITS default 0.5: many existing light curves do not use the middle.
    - Placement: a small GROUP around the time column with `<PARAM name="TIMEPIXR">`, following the pattern of VOTable
      1.5 §4.9 (a PARAM in a GROUP describes the FIELDs it references: the radio frequency example).
    - Examples from providers: TESS SPOC states the middle in its FITS header (`TIMEPIXR = 0.5 / bin time beginning=0
      middle=0.5 end=1`); ATLAS forced photometry states the start ("Modified Julian date of the start of the exposure
      (all exposures are 30s)"). Both are in [evidence/](../evidence/README.md) and are used in the proposal (sections 2
      and 5).
    - A further case, **[ours]**: ASAS-3 gives an HJD and does not say which moment; our timing comparison with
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

## Decisions made while writing the proposal (2026-12-20)

17. **One measurement per `measure` group.** A group holds one value, which may be given both as a flux and as a
    magnitude (Gaia `g_flux` and `g_mag`). Values that cannot be computed from each other by their calibration (TESS
    `SAP_FLUX` and `PDCSAP_FLUX`) are different measurements and go into different groups, which may share the time
    and the flag columns. An error belongs to the value whose UCD begins with the second word of the error's UCD. The
    word "form", used in earlier drafts, is not a VO term and was dropped. (Proposal, section 3.2;
    [coupling-group.md](coupling-group.md), open question 3.)
18. **The rules are written the way IVOA documents write them:** requirements after the use cases (as in MIVOT 1.0,
    section 2.2), an element description with constraints in MUST/MAY (as the Note describes `PHOTCAL`), and an
    interpretation by clients (as MIVOT's reader's guide, section 4.2). (Proposal, sections 2, 3.2, 3.5.)
19. **PhotDM defaults are always applied.** A client always needs the zero-point type and the reference value; when a
    `PARAM` is absent, the PhotDM 1.1 default is implied (`Pogson`; reference value 0, or 1 for `LinearFlux`, section
    3.7). Writers may omit defaults. `softeningParameter` has no usable default and must be given for `Asinh`.
    (Proposal, section 3.3.)
20. **Readers keep accepting the Note's zero-point UCD** `phot.mag;arith.zp`. Writers use a flux UCD (item 9), but the
    Note prescribes the old UCD and providers follow it: ESA (Gaia DR4), GAVO (Gaia DR2), ARI (Gaia DR3), all in
    [evidence/](../evidence/README.md); PhotDM 1.1's own 2MASS example (App. D.2) uses it too, against its Appendix C.
    (Proposal, sections 3.3 and 4.)
21. **The reference magnitude keeps a published zero point recognisable.** The whole zero point could be put into
    `zeroPointFlux` (for Gaia G about 1.8 × 10^10 e⁻/s for magnitude 0), but such a number is unfamiliar to researchers.
    Gaia publishes its zero point as the magnitude of 1 e⁻/s; so `zeroPointFlux` = 1 e⁻/s and `referenceMagnitude` =
    the published value. (Proposal, section 3.3.)
22. **Gaia DR4 zero point in the examples: the value used for the archive.** G = 25.6237, the zero point the Gaia team
    used to convert the archive fluxes into magnitudes (arXiv:2612.03531 v1, section 2.1). With it, `g_flux` and `g_mag`
    agree through the `Pogson` group, so they are rightly one measurement in one `measure` group. The examples show how
    the annotation works; they do not calibrate Gaia data, so the later released value (25.6273, passbands v3.5) is not
    discussed in the proposal. (An earlier draft of 2026-12-20 used 25.6273; changed the same day.)
23. **Two calibrations for one flux.** A flux in instrumental units may be connected to a `Pogson` group (to
    magnitudes) and a `LinearFlux` group (to Jy, PhotDM 1.1 section 3.7). For Gaia G: f0 = 3328.164 Jy (ESA's value)
    and mR = 1.77615 × 10^10 e⁻/s = 10^(0.4 · 25.6237) (derived by us). This form was chosen over the single factor
    (f0 = 1.8738 × 10^-7 Jy, mR = 1) because the two numbers change independently: a new Jy calibration changes only
    f0, a new magnitude zero point only mR. Six significant digits in mR add about 3 × 10^-7 relative error, far below
    the zero point's own precision. Both routes give the same Jy value, and magnitude columns become optional.
    PhotDM describes linear zero points for radio, far-infrared and X-ray; using them for optical instrumental fluxes
    extends their use, not their meaning. (Proposal, section 3.3.)
24. **TESS zero point as the mission states it:** `zeroPointFlux` = 15000 e⁻/s, `referenceMagnitude` = 10, from the
    TESS Instrument Handbook, version 0.1 (draft of 6 December 2018), section 6.7.1, p. 37: "The TESS cameras create
    15,000 e− /s for a star of m = 10" (that is 20.44 mag for 1 e⁻/s). The source does not say whether it applies to
    `SAP_FLUX` or `PDCSAP_FLUX`; both are connected to the group, with a note. No linear group for TESS: the only Jy
    zero point found (SVO, 2631.88 Jy) is SVO's computation, and mixing it with the Handbook would combine two
    sources. (Proposal, section 5.3.)
25. **A time system that the provider does not name is `UNKNOWN`.** ATLAS says only that its MJD is "not corrected to
    Solar System barycentre"; both `refposition` and `timescale` are `UNKNOWN` (values of the IVOA vocabularies cited
    by VOTable 1.5). (Proposal, section 5.4.)
26. **Several quality flags per measurement.** A `measure` group may hold several quality flags; a reader keeps them
    all. Providers often publish more than one flag for one measurement (Gaia DR4: `transit_acq_flags` and
    `transit_proc_flags`; ASAS-SN: `quality` and `detected`); packing them into one integer, as TESS does with
    `QUALITY`, is a provider's choice. The limit of one per role stays for the value and what describes its
    uncertainty: at most one flux member and one magnitude member, each with at most one statistical error, one
    systematic error (Meas 1.0 [meas.003]) and one signal-to-noise ratio. Several times stay allowed when they differ
    in role or in `TIMESYS`. A reader ignores a member whose role is not in the role table, so that later roles do not
    break older readers. Flags given per transit are members of every group of that transit; flags given per CCD in
    arrays whose elements the file does not assign are left out. (Proposal, sections 3.2 and 5; the former open issue 3
    is removed, and the later issues are renumbered.)
27. **Only values are calibrated by a `PHOTCAL` group.** A `Pogson` or `Asinh` zero point applied to a flux error gives
    nonsense (a `LinearFlux` one would give the right answer), and with two calibrations for one flux the error would
    sit in a group that must not be applied to it. The `measure` group already pairs the error with its value. Writers
    SHOULD NOT list errors, signal-to-noise ratios, times or flags in a `PHOTCAL` group. Not a MUST: the Note's own
    example gives `flux_error` the attribute `ref="phot_sys-G"` (Note, section 4.2), and files that follow the Note stay
    valid. For files without `measure` groups, the fallback of section 3.5 no longer takes a column with a `stat.error`,
    `stat.error.sys` or `stat.snr` UCD for a value. (Proposal, sections 3.3 and 3.5.)
28. **Ancillary members.** A client may need the TESS background (`SAP_BKG`) as a curve of its own, linked to the flux
    it belongs to, e.g. to mask points where the background is high; the same holds for seeing, airmass, centroids
    and the exposure time. A role for each would never end, so the role table gets one row, "ancillary quantity: any
    other UCD". An ancillary member is not a value (a background is `instr.background`, not `phot.flux`), and its error
    is paired by the existing rule, which now says "member" instead of "value". The sentence "a reader ignores a member
    whose role is not in the role table" (item 26) is removed: with this row no role is unknown, and a script that does
    not need a member simply does not use it. A column shared by several values (one background for several apertures)
    is listed in each group, as `TIME` is. `SAP_BKG` is listed only in the `SAP_FLUX` group: the file does not say that
    it describes `PDCSAP_FLUX`. Considered and not taken: a measurement of any quantity with a nested
    `GROUP name="related" ref="…"` between groups, because VOTable 1.5 gives `GROUP/@ref` no general meaning (for
    `TABLE` and `VALUES` it means "the same, reused"), and it would widen the proposal to non-photometric series, which
    the Note leaves out ("Non-photometric time series will replace this mechanism with some other requirement",
    Note, section 3.2). A rule "at most one ancillary member per UCD" was dropped as a corner case; it is open issue 7.
    (Proposal, sections 3.2, 3.5, 5.3; UC3.)
29. **Refined calibrations are added, never replaced.** Gaia DR4 made its archive magnitudes with the zero points of the
    intermediate passbands v3.4 (G 25.6237) and published the official v3.5 (G 25.6273, "recommended"); the fluxes are
    "unaffected" (ESA DR4 passbands page and `zeropt_v3.4.txt`, `zeropt_v3.5.txt`, in
    [evidence](../evidence/README.md)). This is the new use case UC6, with the requirement "Stability". A refined
    calibration is a new `PHOTCAL` group; the old one stays, and a magnitude column keeps the group it was computed
    with. Each group carries the PhotDM 1.1 term `PhotCal.identifier` as the `PARAM` `photCalIdentifier`; two groups
    of the same `zeroPointType` for one column MUST have different identifiers, and a script chooses by identifier. A
    `DESCRIPTION` alone was not enough, because a script cannot choose by free text. No group is marked as preferred.
    A mark for the recommended group was considered and left as open issue 8, because Note-only readers that compare
    `ucd="phot"` exactly would miss a marked group.
    Group `ID`s stay the same in later files (SHOULD: VOTable makes an `ID` unique only within one document). A column's
    `ref` stays on the original group, and new groups are listed by `FIELDref`. A hypothetical refinement with
    real-looking numbers was rejected: readers drop the word "hypothetical" and take the numbers as fact. The Gaia
    calibration details (BP and RP, the Jy zero point of the new set) are out of the proposal's scope. This updates
    item 22: the released value is now named in UC6, while the examples keep 25.6237, the value of the archive
    magnitudes. (Proposal, UC6, requirements, section 3.3.)
30. **`PARAMref` in `PHOTCAL`; placement left open.** VOTable 1.5 lets a `GROUP` hold "any mixture of FIELDreferences,
    PARAMeters, PARAMreferences and other GROUPs" (section 4.9), and a `PARAMref` may carry a `utype` and a `ucd`
    (section 9.1). The proposal now says so explicitly for calibration terms: the `PARAMref` carries the term's `utype`,
    and the value, unit and datatype come from the referenced `PARAM`. Light curves built on the fly from a database
    often have the filter identifier, the zero point and the effective wavelength as `PARAM`s of the table already;
    referring to them writes each value once. Where the groups are placed is left as open issue 9: section 4.9 says a
    `FIELDref` refers to a `FIELD` "defined elsewhere in the parent TABLE" and a `PARAMref` to a `PARAM` "defined
    elsewhere in the parent TABLE or RESOURCE", which the schema does not enforce; the Note puts `PHOTCAL` at `RESOURCE`
    level, reached by `ref` (Note, sections 3, 4.1, 4.2), while the groups we propose list columns by `FIELDref`.
    (Proposal, section 3.3; open issue 9.)
31. **`ref` or `FIELDref` between a value and its `PHOTCAL` group: left open.** The Note requires "FIELDs (and possibly
    PARAMs) MUST reference the group using the VOTable ref attribute" (Note, section 3.1). Section 3.2 of the proposal
    allows either route, "both ways are valid and add up", and a column with several calibrations needs `FIELDref`,
    because `ref` holds one identifier only (section 3.3). A file that connects its values by `FIELDref` alone is then
    valid under the proposal but breaks the Note's MUST, and a client that knows only the Note finds no calibration,
    contrary to section 4. Three ways were considered: (a) a value SHOULD keep `ref` to one of its groups, and further
    groups are listed by `FIELDref`; (b) both routes stay equal, and section 4 is qualified ("when the values keep their
    `ref`"); (c) an open issue. We chose (c), so that the conflict is described for discussion rather than settled by
    us. (Proposal, open issue 10.)
