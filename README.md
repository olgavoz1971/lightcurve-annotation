# Light curve annotation in VOTable

**Status: work in progress, for discussion. This is not an IVOA document.**

This repository collects use cases from real archives and proposals for annotating photometric time series in
VOTable. The goal is that a deterministic, rule-based script can, from the metadata alone and without reading column names:

- find the role of each column (value, error, time, quality flag, limit);
- pair values with their errors, flags and times;
- convert fluxes and magnitudes into calibrated values, so that archives can be compared;
- interpret the time stamps.

The starting point is the IVOA Note
[Time Series: Annotation of light curves in VOTable](https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/TimeSeries.pdf)
(version 0.1, 2023-11-22). The annotation reuses existing IVOA standards (VOTable, PhotDM, Meas, UCD, VOUnits) and
FITS where possible. Anything new is marked and justified. Every rule in the discussion notes is labelled either with
the document it comes from or as our own pattern.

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
