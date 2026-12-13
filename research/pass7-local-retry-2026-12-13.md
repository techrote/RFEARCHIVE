# Impedans RFEA Pass 7 retry, 13 December 2026

Ran the exact historical Pass 7 retrieval overlay (SHA-256 `bdbda12db37315811aba8c8ab384997aefb9722ce1811b7f09753fbf0cabc897`) against a separate hash-verified copy of the 58 original PDFs. The underlying corpus and prior report were not replaced. Pass 7 attempted 36 unresolved IDs; the separately recorded unlocated manual was not attempted automatically.

- **12 additional PDFs / 74,392,164 bytes**: all 12 identities checked from cover, title page, official publication number, or primary archive provenance; each hash distinct and absent from the baseline.
- **70 candidates / 284,167,229 bytes** after the update. Every original remained byte-identical to the Pass 6 manifest.
- **24 unresolved attempted targets**, plus the **Semion RFEA System Installation & User Guide, Revision 2.7**. Nothing here substantiates recovery of that manual.
- The PDF addendum and detailed new-file SHA-256 receipt are held privately. This repository records metadata and source URLs, not third-party PDF bytes.

| ID | Item | Pages | URL | Identity check |
| --- | --- | ---: | --- | --- |
| A13 | SE11 — Characterization of SiO2 pattern transfer in an ALE process using the Semion RFEA | 4 | [Source](https://web.archive.org/web/20231130072954id_/https://www.impedans.com/wp-content/uploads/2023/03/SE11-AppNote.pdf) | First page: application note SE11 and matching subject. |
| A14 | SE02 — Ion flux and ion distribution function measurements in synchronously pulsed inductively coupled plasmas | 2 | [Source](https://web.archive.org/web/20231130070857id_/https://www.impedans.com/wp-content/uploads/2023/03/SE02-AppNote.pdf) | First page: application note SE02 and matching subject. |
| M12 | Quantum brochure BR-0013-03 | 2 | [Source](https://web.archive.org/web/20220331110849id_/https://impedans.com/wp-content/uploads/2021/12/Quantum_BR-0013-03.pdf) | Quantum System brochure on title page; BR-0013-03 supported by original manufacturer URL and archived filename. |
| M13 | Semion in ALD/ALE Applications, October 2021 (21 pages) | 21 | [Source](https://web.archive.org/web/20220331110951id_/https://impedans.com/wp-content/uploads/2021/12/Semion_ALD_ALE_Applications.pdf) | Matching cover title, manufacturer and 21-page count. |
| P11 | US12749649B2 | 13 | [Source](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12749649) | Scanned cover OCR: US 12,749,649 B2; Gahan and Scullin; USPTO source. |
| P12 | EP4376050B1 | 16 | [Source](https://data.epo.org/publication-server/rest/v1.2/publication-dates/2025-07-23/patents/EP4376050NWB1/document.pdf) | EPO cover: EP 4 376 050 B1, shielded ion energy analysis. |
| P15 | EP4682943A3 — 2026-05-13 | 4 | [Source](https://data.epo.org/publication-server/rest/v1.2/publication-dates/2026-05-13/patents/EP4682943NWA3/document.pdf) | EPO cover: EP 4 682 943 A3; 13 May 2026. |
| P16 | EP4657509A3 — 2026-03-11 | 4 | [Source](https://data.epo.org/publication-server/rest/v1.2/publication-dates/2026-03-11/patents/EP4657509NWA3/document.pdf) | EPO cover: EP 4 657 509 A3; 11 March 2026. |
| S18 | Coumou and Clark et al. — Ion Energy Distribution Skew Control Using Phase-Locked Harmonic RF Bias Drive (2014) | 14 | [Source](https://www.researchgate.net/profile/David-Coumou/publication/263813610_Ion_Energy_Distribution_Skew_Control_Using_Phase-Locked_Harmonic_RF_Bias_Drive/links/54254db00cf238c6ea73fd51/Ion-Energy-Distribution-Skew-Control-Using-Phase-Locked-Harmonic-RF-Bias-Drive.pdf) | Cover: exact Coumou and Clark title, authors, and IEEE journal issue. |
| S25 | Arts et al. — Impact of Ions on Film Conformality and Crystallinity during Plasma-Assisted Atomic Layer Deposition of TiO2 (2021) | 9 | [Source](https://pure.tue.nl/ws/portalfiles/portal/176341618/acs.chemmater.1c00781.pdf) | TU/e cover: exact title, Arts et al., 2021. |
| S33 | Faraz et al. — Supplementary information, PSST 28 024002 (2019), 17 pages | 17 | [Source](https://www.researchgate.net/profile/Tahsin-Faraz/publication/331589715_Faraz_et_al_Supplementary_information_2019_Plasma_Sources_Sci_Technol_28_024002pdf/data/5c8232ea299bf1268d44c1a7/Faraz-et-al-Supplementary-information-2019-Plasma-Sources-Sci-Technol-28-024002.pdf) | Supplementary information cover, Faraz et al. matching paper, 17 pages. |
| T09 | Karsten Arts — Conformality and the role of ions during plasma-assisted atomic layer deposition (2021) | 190 | [Source](https://pure.tue.nl/ws/portalfiles/portal/183284224/20210915_CO_Arts_hf.pdf) | TU/e cover: exact thesis title, Karsten Arts, 2021. |

## Unresolved after this pass

- **M06**: Semion Standard technical presentation, November 2024
- **M11**: Impedans instrument catalogue (earlier edition)
- **M25**: Semion RFEA System Installation & User Guide, Revision 2.7 (60 pages)
- **P10**: JP7743276B2
- **P14**: EP4293700B8 — 2025-12-03
- **S01**: Gahan, Dolinaj & Hopkins: retarding field analyzer at an RF-biased electrode (2008)
- **S02**: Gahan, Dolinaj & Hopkins: comparison of Langmuir probe and RFEA (2008)
- **S03**: Retarding field analyzer for ion energy distribution measurement through an RF or pulsed biased sheath (2009)
- **S05**: Characterization of asymmetric parallel-plate RF discharge using RFEA (2012)
- **S07**: Spatially resolved RFEA for uniformity analysis across a semiconductor wafer (2014)
- **S08**: Measurement of deposition rate and ion energy distribution with embedded QCM (2016)
- **S09**: IEDF distortion and resolution considerations for RFEA operation at high voltages (2017)
- **S10**: Ries et al., relative calibration of an RFEA sensor array (2021)
- **S11**: Driving frequency effects in magnetron sputtering
- **S12**: ECWR-assisted HiPIMS plasma diagnostic study
- **S15**: Sharma et al. — Ion angle distribution measurement with a planar retarding field analyzer (2015)
- **S16**: Baloniak et al. — Calibration of a miniaturized retarding field analyzer for low-temperature plasmas (2010)
- **S21**: Profijt et al. — The Influence of Ions and Photons during Plasma-Assisted ALD of Metal Oxides (2010)
- **S26**: Cunge et al. — Measuring ion velocity distribution functions through high-aspect ratio holes in inductively coupled plasmas (2016)
- **S27**: Zhang et al. — Ion energy and angular distributions in planar Ar/O2 inductively coupled plasmas: hybrid simulation and experimental validation (2019)
- **S29**: Dittmar et al. — Measuring Ion Energy Distributions by Retarding Field Energy Analyzer and Using Low-Energy Ions for Si-ALE by Cl2 (2023)
- **S30**: Brihoum et al. — Ion flux and ion distribution function measurements in synchronously pulsed inductively coupled plasmas (2013)
- **S31**: Marinov et al. — Extraction and neutralization of positive and negative ions from a pulsed electronegative inductively coupled plasma (2015)
- **T05**: David Hamilton Clark — Ion Energy Distribution Functions Using Multi-frequency Harmonic Drive (2013)
- **T06**: Matthew Lowell Talley — High Voltage RFEA Design, Optimization, and Operation in the Cathode of a Dual Frequency Capacitively Coupled Plasma (2018)
