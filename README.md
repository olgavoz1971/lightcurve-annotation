# Light curve annotation in VOTable

**Status: work in progress, for discussion. This is not an IVOA document.**

This repository collects use cases from real archives and proposals for annotating photometric time series in
VOTable. The goal is that a deterministic script can, from the metadata alone and without reading column names:

- find the role of each column (value, error, time, quality flag, limit);
- pair values with their errors, flags and times;
- convert fluxes and magnitudes into calibrated values, so that archives can be compared;
- interpret the time stamps.

The starting point is the IVOA Note
[Time Series: Annotation of light curves in VOTable](https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/TimeSeries.pdf)
(version 0.1, 2023-11-22). The annotation reuses existing IVOA standards (VOTable, PhotDM, Meas, UCD, VOUnits) and
FITS where possible. Anything new is marked and justified. Every rule in the discussion notes is labelled either with
the document it comes from or as our own pattern.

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
