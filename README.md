# Extending the light-curve annotation in VOTable

**Status: work in progress, for discussion. This is not an IVOA document.**

## Motivation

This work started from a practical task: building a client that finds light curves of one object in many archives.
Going through about twenty archives, we found that their light curves are very varied, and that this variety cannot
always be fully described with the IVOA Note
[Time Series: Annotation of light curves in VOTable](https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/TimeSeries.pdf)
(version 0.1, 2023) as it stands.

The annotation, as we understand it, is needed so that a script, reading only the metadata and never the column names,
can recognise the role of each column, pair each value with its error, time and flags, convert between fluxes,
magnitudes and calibrated units, and so compare light curves from different archives.

The main points of the proposed extension:

- **Coupling:** a VOTable GROUP that lists a value together with its errors, times and flags, each with an explicit
  role. The Note's link from a column to its calibration stays valid.
- **Photometric calibration:** the calibration terms extended and aligned with the Photometry Data Model and with
  current practice, so that, for example, fluxes in electrons per second, as Gaia publishes them, can be calibrated
  from the metadata alone.
- **Time:** which moment of the exposure a time stamp refers to.

Terms are reused from existing standards (VOTable, PhotDM, Meas, UCD, VOUnits, FITS); anything new is marked as our
own pattern. The cases come from files the archives publish.

**The proposal:** [Light curve annotation](proposal/light-curve-annotation.md). The documents in
[discussion/](discussion/) give the reasons behind it.

## Terms used in these documents

Each discussion document defines "the Note" at its top; the other short names are listed here.

| Term | Meaning |
| --- | --- |
| the Note | IVOA Note *Time Series: Annotation of light curves in VOTable*, version 0.1 (Nebot et al.; title page 2020-05-05, published 2023-11-22) |
| PHOTCAL group | The Note's VOTable GROUP holding the photometric calibration of one band (filter, zero point, magnitude system); value columns point to it with `ref` |
| PhotDM | IVOA Photometry Data Model, version 1.1 (Recommendation 2022). "App. C" is its appendix C, the list of UTypes |
| Meas | IVOA Measurements data model, version 1.0 (2022): a measured value with its statistical and systematic errors |
| UCD | Unified Content Descriptor: a controlled word list (UCD list 1.6) saying what kind of quantity a column holds, e.g. `phot.mag`, `stat.error` |
| utype | A VOTable attribute that points to a data-model element, e.g. `photdm:PhotCal.zeroPoint.flux.value` |
| VO-DML, MIVOT | The IVOA language for describing data models, and the IVOA syntax for mapping VOTable content to such models; mentioned for context only |
| VOUnits | IVOA rules for writing units, version 1.1 |
| FIELDref, PARAMref | VOTable elements inside a GROUP that point to a column (FIELD) or a constant (PARAM) |
| our pattern, [ours] | A use that no cited document prescribes; proposed by us and marked as such |
| [doc] | A rule taken from a cited document, with its section |

## Contents

| Path | What |
| --- | --- |
| [proposal/light-curve-annotation.md](proposal/light-curve-annotation.md) | The proposal: *Light curve annotation* (first draft) |
| [references.md](references.md) | The standards and documents used, with versions and links |
| [discussion/annotated-cases.md](discussion/annotated-cases.md) | All evidence cases annotated as the proposal describes, with what remains open |
| [discussion/decisions.md](discussion/decisions.md) | Decisions behind the proposal, with their reasons and sources |
| [discussion/standards.md](discussion/standards.md) | What the existing standards already give, and where they disagree |
| [discussion/coupling-group.md](discussion/coupling-group.md) | Which columns belong together: alternatives |
| [evidence/](evidence/) | Small responses of public services, quoted as evidence |

## Discussion

Comments and objections are welcome as GitHub issues.

## License

The text in this repository is licensed under [CC BY 4.0](LICENSE). Excerpts of archive data and responses of public
services in [evidence/](evidence/) remain under the terms of their sources, which are named in each file.
