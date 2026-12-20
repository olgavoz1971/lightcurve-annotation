# Evidence

Responses of public services, as the providers publish them, kept as evidence for statements in the discussion notes.
Files are unchanged; an "excerpt" file keeps the first lines unchanged and says so in an added first line. Nothing here
is produced by our own services or tools. The files remain under the terms of their sources.

| File | Source | Fetched | Used for |
| --- | --- | --- | --- |
| `vizier_B_gcvs_gcvs_cat_1row_20261219.vot` | VizieR (CfA mirror), catalogue B/gcvs/gcvs_cat (General Catalogue of Variable Stars), one row: `https://vizier.cfa.harvard.edu/viz-bin/votable?-source=B/gcvs/gcvs_cat&-out.max=1&-out.all` | 2026-12-19 | UCD `meta.code.error` on both limit flags (`l_`) and uncertainty flags (`u_`) |
| `svo_fps_2MASS.H_20261220.vot` | SVO Filter Profile Service, `https://svo2.cab.inta-csic.es/theory/fps/fps.php?ID=2MASS/2MASS.H` | 2026-12-20 | zero-point UCD `phot.flux.density`; `ZeroPointType` as a string; `MagSys` = `Vega`; utype letter case |
| `esa_gaia_dr4_ccd_4295806720_20261207.xml` | ESA Gaia archive, DataLink product: `https://gea.esac.esa.int/data-server/data?ID=Gaia+DR4+4295806720&RETRIEVAL_TYPE=EPOCH_PHOTOMETRY_CCD&LINKING_PARAMETER=SOURCE_ID` | 2026-12-07 | case 3: PHOTCAL group listing ten columns by FIELDref without roles; `flux_over_error` with UCD `stat.snr` |
| `gavo_gaia_dr2_1866721434011386240_G_20261220.vot` | GAVO Data Center (DaCHS), Gaia DR2 light curve: `http://dc.g-vo.org/gaia/q2/tsdl/dlget?ID=1866721434011386240&BANDPASS=G` | 2026-12-20 | FIELD `ref` and group `FIELDref utype="adhoc:location"` together; MIVOT `ivoa:Measurement` with `value` and `statError` |
| `ari_gaia_dr3_4090664085620846720_20261220.vot` | ARI Heidelberg, Gaia DR3 light curve: `https://gaia.ari.uni-heidelberg.de/timeseries/gaiadr3?sourceid=4090664085620846720` | 2026-12-20 | group utype `timeseries:PhotometryPoint` |
| `mmt9_AA_And_excerpt_20261216.txt` | Mini-MegaTORTORA archive, text photometry endpoint `http://survey.favor2.info/favor2/photometry/text` (request parameters not recorded) | 2026-12-16 | case 1: `Mag`, `Magerr`, `MagCalib`; "MagCalib = Mag + (B-V)*ColorTerm" |
| `asassn_v3_transient_9100_sub_excerpt_20261215.ecsv` | ASAS-SN Sky Patrol V3, `https://asassn-v3.ifa.hawaii.edu/v3/transients/9100/lc` (format ecsv, cols full, product sub; exact query string not recorded) | 2026-12-15 | case 2: column descriptions ("BJD_TDB at mid-exposure"; "detected: magnitude; not detected: 5-sigma limit …") |
| `aavso_vsx_delim_header_20261210.txt` | AAVSO VSX, `https://vsx.aavso.org/index.php?view=api.delim&ident=<AUID>&delimiter=@@@`; header line only, because the rows carry observer names | 2026-12-10 | case 4: `mag`, `uncert`, `band`, `fainterThan` |
| `asas3_013725-4540.7_excerpt_20261220.txt` | ASAS, `https://www.astrouw.edu.pl/cgi-asas/asas_cgi_get_data?013725-4540.7,asas3` | 2026-12-20 | case 5: `MAG_x`, `MER_x` columns |
| `asas_explanations_excerpt_20261220.txt` | ASAS help page `https://www.astrouw.edu.pl/asas/explanations.html` | 2026-12-20 | case 5: "ERR_x are not individual photometric errors, but average for the frame" |
| `atlas_forcedphot_resultdesc_excerpt_20261220.txt` | ATLAS forced photometry, `https://fallingstar-data.com/forcedphot/resultdesc/` | 2026-12-20 | time stamp at the start of the exposure (decisions, item 14) |
| `asassn_v3_transient_9100_sub_ref_excerpt_20261215.ecsv` | ASAS-SN Sky Patrol V3, `https://asassn-v3.ifa.hawaii.edu/v3/transients/9100/lc` (format ecsv, cols full, product sub_ref; exact query string not recorded) | 2026-12-15 | case 2: "flux_err": "Per-exposure uncertainty; shared reference term omitted."; reference errors per reference image, selected by `reference_index` |
| `esa_gaia_dr4_epoch_1936512041221649536_20261208.xml` | ESA Gaia archive, DataLink product: `https://gea.esac.esa.int/data-server/data?ID=Gaia+DR4+1936512041221649536&RETRIEVAL_TYPE=EPOCH_PHOTOMETRY&LINKING_PARAMETER=SOURCE_ID` | 2026-12-08 | one time column per band (`g_obs_time`, `bp_obs_time`, `rp_obs_time`), each listed in its band's PHOTCAL group |
| `asassn_v3_star_24883984_excerpt_20261215.ecsv` | ASAS-SN Sky Patrol V3, `https://asassn-v3.ifa.hawaii.edu/v3/stars/24883984/lc?format=ecsv&cols=full` (exact query string not recorded) | 2026-12-15 | three forms of one instant: `bjd`, `jd`, `ut_date` |
| `fram_photometry_votable_excerpt_20261220.txt` | FRAM archive, `http://fram.fzu.cz/archive/photometry/votable?ra=24.3543&dec=-45.6778&sr=0.000833` (the server writes the VOTable with astropy) | 2026-12-20 | two forms of one instant: `mjd`, `time` |
