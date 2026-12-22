Title: Gaia DR4 passbands for G, G_BP, G_RP

 These tabular data describes the photometric system defined by the G,
    G_BP_ and G_RP_ Gaia bands for Gaia Data Release 4.

    The tables provide the full passband and the corresponding zero point
    for each of the photometric bands. The zero points are available both
    in the VEGAMAG and AB systems.

    The passband calibration is based on the modelling of a set of
    corrections applied to pre-launch knowledge of the instrument, to find
    the best match between observed and synthetic photometry for a set of
    calibrators. For DR4 a large set of calibrators covering a wide range
    of spectra types was used for the passband calibration.

    For these sources reconstructed SEDs were obtained from externally
    calibrated Gaia BP/RP spectra.

Details published here: https://www.cosmos.esa.int/web/gaia/dr4-passbands

Data license: see https://www.cosmos.esa.int/web/gaia-users/license

Acknowledgement and citation instructions: 

When using this data set, we ask you to recognise the teams involved in the creation of these data sets by referencing:

Data set: Gaia DR4 passbands for G, G_BP, G_RP
Credits: ESA/Gaia DPAC, P. Montegriffo, F. De Angeli, M. Riello, M. Bellazzini, E. Pancino, D. W. Evans, and CU5/PhotPipe team
Citation: "Gaia Data Release 4: Photometric calibrations and catalogue" by Evans D.W., et al., 2026, A&A and "Gaia Data Release 4: External calibration of BP/RP low-resolution spectroscopic data" by Montegriffo P., De Angeli F., Andrae R., et al., 2026, A&A​​​​​​​.

Find both papers here: https://www.cosmos.esa.int/web/gaia/dr4-papers


File Summary:
--------------------------------------------------------------------------------
 FileName                   Lrecl  Records   Explanations
--------------------------------------------------------------------------------
ReadMe                         80        .   This file
ExtPhotSystemDR4_v3.4.txt     103      781   G, G_BP_ and G_RP_ passbands used 
                                              to generate the magnitudes and 
                                              astrophysical parameters included 
                                              in Gaia DR4 (not included here)
ExtPhotSystemDR4_v3.5.txt     103      781   G, G_BP_ and G_RP_ recommended 
                                              passbands to properly model Gaia 
                                              DR4 photometric system
zeropt_v3.4.txt                67        3   G, G_BP_ and G_RP_ zero points used 
                                              to generate the magnitudes and 
                                              astrophysical parameters included 
                                              in Gaia DR4 (not included here)
zeropt_v3.5.txt                67        3   G, G_BP_ and G_RP_ recommended zero 
                                              points
--------------------------------------------------------------------------------


Byte-by-byte Description of files: ExtPhotSystemDR4_v3.5.txt
--------------------------------------------------------------------------------
   Bytes Format Units   Label     Explanations
--------------------------------------------------------------------------------
   1-  7  F7.2  nm      lambda    Wavelength
  11- 23  E13.9 mag     GPb       ?=99.99 G transmissivity curve at the
                                   corresponding wavelength (1)
  27- 39  E13.9 mag   e_GPb       ?=99.99 Uncertainty on the G transmissivity   
                                   curve (1)
  43- 55  E13.9 mag     BPPb      ?=99.99 BP transmissivity curve at the
                                   corresponding wavelength (1)
  59- 71  E13.9 mag   e_BPPb      ?=99.99 Uncertainty on the BP transmissivity
                                   curve (1)
  75- 87  E13.9 mag     RPPb      ?=99.99 RP transmissivity curve at the
                                   corresponding wavelength (1)
  91-103  E13.9 mag   e_RPPb      ?=99.99 Uncertainty on the RP transmissivity
                                   curve (1)
--------------------------------------------------------------------------------
Note (1): In correspondence to wavelength values where the passband is not
   defined, both transmissivity and uncertainty are set to 99.99.
--------------------------------------------------------------------------------

Byte-by-byte Description of file: zeropt_v3.5.txt
--------------------------------------------------------------------------------
   Bytes Format Units   Label     Explanations
--------------------------------------------------------------------------------
   2-  3  A2    ---     Filter    [G, BP, RP] photometric band
   6- 12  F7.4  ---     ZpVEG     VEGAMAG system zero point
  15- 20  F6.4  ---     e_ZpVEG   VEGAMAG system zero point uncertainty
  23- 29  F7.4  ---     ZpAB      AB system zero point
  32- 37  F6.4  ---     e_ZpAB    AB system zero point uncertainty
  40- 52 E13.8  ---     c_lambda  Flux conversion factor (W m^-2 nm^-1)
  55- 67 E13.8  ---     c_nu      Flux conversion factor (W m^-2 Hz^-1)
--------------------------------------------------------------------------------
