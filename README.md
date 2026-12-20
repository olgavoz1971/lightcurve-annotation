# Extending the light-curve annotation in VOTable

**Status: work in progress, for discussion. This is not an IVOA document.**

The IVOA Note
[Time Series: Annotation of light curves in VOTable](https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/TimeSeries.pdf)
(version 0.1, 2023) gives a light curve its photometric calibration. It does not say which columns belong together. A
program still has to guess from column names which error belongs to which flux, which time to which band, and whether
a magnitude is a measurement or a limit. With tables such as Gaia DR4 epoch photometry, where one calibration group
holds several fluxes, errors and times, these guesses fail.

We propose an extension of the Note so that a deterministic, rule-based script can read a light curve from its
metadata alone: recognise the role of each column, pair values with their errors, times and flags, convert fluxes and
magnitudes to calibrated values to compare archives, and interpret the time stamps.

The main points:

- **Coupling:** a VOTable GROUP that lists a value together with its errors, times and flags, each with an explicit
  role. The Note's link from a column to its calibration stays valid.
- **Photometric calibration:** the calibration terms completed and aligned with the Photometry Data Model and with
  current practice.
- **Time:** which moment of the exposure a time stamp refers to.

Terms are reused from existing standards (VOTable, PhotDM, Meas, UCD, VOUnits, FITS); anything new is marked as our
own pattern. The cases come from files the archives publish.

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
| [references.md](references.md) | The standards and documents used, with versions and links |
| [discussion/decisions.md](discussion/decisions.md) | Positions reached so far |
| [discussion/standards.md](discussion/standards.md) | What the existing standards already give, and where they disagree |
| [discussion/coupling-group.md](discussion/coupling-group.md) | Which columns belong together: alternatives |
| [evidence/](evidence/) | Small responses of public services, quoted as evidence |

## Discussion

Comments and objections are welcome as GitHub issues.

## License

The text in this repository is licensed under [CC BY 4.0](LICENSE). Excerpts of archive data and responses of public
services in [evidence/](evidence/) remain under the terms of their sources, which are named in each file.
