# References

Versions as used in the discussion (checked 2026-12-19/20). Section numbers in the notes refer to these versions.

## The starting point

| Document | Version | Link |
| --- | --- | --- |
| Time Series: Annotation of light curves in VOTable | IVOA Note 0.1, 2023-11-22 (its title page says "IVOA Note 2020-05-05") | <https://www.ivoa.net/documents/Notes/LightCurveTimeSeries/20231122/TimeSeries.pdf> |

## IVOA standards

| Document | Version | Link |
| --- | --- | --- |
| VOTable Format Definition | REC 1.5, 2025-01-16 | <https://www.ivoa.net/documents/VOTable/20250116/REC-VOTable-1.5.pdf>; schema <https://www.ivoa.net/xml/VOTable/VOTable-1.5.xsd> |
| Photometry Data Model (PhotDM) | REC 1.1, 2022-11-01 (latest) | <https://www.ivoa.net/documents/PHOTDM/20221101/REC-PhotDM-1.1-20221101.pdf>; VO-DML <https://github.com/ivoa-std/PhotDM/blob/master/Phot-v1_1.vo-dml.xml> |
| Astronomical Measurements Model (Meas) | REC 1.0, 2022-10-04 | <https://www.ivoa.net/documents/Meas/20221004/REC-Meas-1.0-20221004.pdf> |
| Coordinates Model (Coords) | REC 1.0, 2022-10-04 | <https://www.ivoa.net/documents/Coords/20221004/REC-Coords-1.0-20221004.pdf> |
| UCD1+ controlled vocabulary, list of terms | EN 1.6, 2024-12-18 | <https://www.ivoa.net/documents/UCD1+/20241218/EN-UCDlist-1.6-20241218.pdf> |
| Units in the VO (VOUnits) | REC 1.1, 2023-12-15 | <https://www.ivoa.net/documents/VOUnits/20231215/REC-VOUnits-1.1.pdf> |
| Observation Data Model Core Components (ObsCore) | REC 1.1, 2017-05-09 | <https://www.ivoa.net/documents/ObsCore/20170509/REC-ObsCore-v1.1-20170509.pdf> |
| Simple Spectral Access Protocol (SSA) | REC 1.1, 2012-02-10 | <https://www.ivoa.net/documents/SSA/20120210/REC-SSA-1.1-20120210.pdf> |
| Spectrum Data Model | REC 1.2, 2023-12-15 | <https://www.ivoa.net/documents/SpectrumDM/20231215/REC-SpectrumDM-1.2-20231215.pdf> |
| Model Instances in VOTables (MIVOT) | REC 1.0, 2023-06-20 | <https://www.ivoa.net/documents/MIVOT/20230620/REC-mivot-1.0.pdf> (context and terms only; not proposed here) |
| A Proposal for a TIMESYS Element in VOTable | Note 1.1, 2018-12-12 | <https://www.ivoa.net/documents/Notes/TimeSys/20181212/NOTE-timesysnote-1.1-20181212.pdf> |

## Other standards

| Document | Version | Link |
| --- | --- | --- |
| Definition of the Flexible Image Transport System (FITS) | 4.0 | <https://fits.gsfc.nasa.gov/standard40/fits_standard40aa-le.pdf> |
| Rots et al. 2015, Representations of time coordinates in FITS | A&A 574, A36 | <https://doi.org/10.1051/0004-6361/201424653> |

## Earlier IVOA work on time series

| Document | Version | Link |
| --- | --- | --- |
| Employing SimpleTimeSeries for representing time series (Graham, Solano, Cresitello-Dittmar, Laurino) | IVOA Note 2014-05-13 | <https://www.ivoa.net/documents/Notes/simpletimeseries/20140513/> |
| Time Series Cube Data Model (Nádvorník, Škoda, Morris, Tvrdík) | IVOA Note, version 1.1; title page 2017-12-15, published 2019-03-18 | <https://www.ivoa.net/documents/Notes/CubeDM/20190318/> |
| Source and discussion of the light-curve Note (issues and pull requests, 2020) | repository; the 2023 text equals the May 2020 text plus one author | <https://github.com/ivoa/TimeSeries> |
| TimeSeries Discovery and Access, DAL procedure | draft, 2021 | <https://github.com/ivoa/TimeSeriesDiscoveryAndAccess> |
| ObsCore Metadata Extension for Time Properties | DM WG draft, last change 2025-04-28 | <https://github.com/ivoa-std/ObscoreTimeExtension> |

Instrument cited as an example:

- ULTRACAM, a triple-beam camera that measures three bands at the same time: V. S. Dhillon et al. 2007, MNRAS 378, 825,
  <https://doi.org/10.1111/j.1365-2966.2007.11881.x>, arXiv:0704.2557.

Internal drafts on the IVOA wiki (read 2026-12-20; not published as IVOA documents, cited as background only):

- TimeSeries utypes, F. Bonnarel, InterOp November 2018, TDIG session, 13 slides:
  <https://wiki.ivoa.net/internal/IVOA/InterOpNov2018TDIG/TimeSeriesUtypes.pdf>
- IVOA TimeSeries data modelling and representation, version 1.0 (Bonnarel, Louys, Nebot, Michel, Cresitello-Dittmar;
  editor Nebot), dated 2018-11-04 on its title page; unfinished draft, not found among the published IVOA Notes:
  <https://wiki.ivoa.net/internal/IVOA/TimeSeries/TSSerializationNote.pdf>

These documents predate Meas 1.0 and Coords 1.0 (2022), PhotDM 1.1 (2022), MIVOT 1.0 (2023) and VOTable 1.5 (2025);
they are read with that in mind (see working rule 5 in [discussion/decisions.md](discussion/decisions.md)).
