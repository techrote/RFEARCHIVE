# Experimental and calibration evidence

Historical synthesis from Pass 3–5; exact source IDs and URLs in the cumulative index. Original PDF identity verification remains outstanding.

## Faraz effective collecting area

- T08: *Expanding the toolbox of atomic scale processing*, 14 June 2019, ISBN 978-90-386-4793-7, 283 PDF pages. Chapter 6 starts printed p.181; section 6.2 pp.186–187 (PDF pp.196–197) and Appendix 6 Fig A6.1. T08 was subsequently reported downloaded (35,274,859 bytes).
- S33: separately identified 17-page supplementary information for PSST 28 024002 (2019); Fig S1 p.2 and Eqs S1–S5 pp.4–5. Exact supplement remains unresolved as a PDF download.
- S32 DOI 10.1088/1361-6595/aaf2c7. T04 Fig.2.4 is a published reproduction.
- 37 × 800 µm diameter gives 18.598 mm², consistent with ~19 mm². Effective area 0.39 ± 0.09 mm² (~23% relative spread); effective entrance-to-collector transmission ~2.05%. Calibration compared collector current with capacitive planar probe (CPP) current density in 26 conditions. Solid markers: 7.5 mTorr; hollow: 15 mTorr except H₂ 19 mTorr. ICP markers: square 100 W, up triangle 200 W, circle 300 W, down triangle 400 W, star 500 W. Gas set Ar/O₂/H₂/N₂.
- [18 approximate plot points](../data/faraz_figure_S1_partial_digitization.csv) recovered by visual reading. Approximate pixel reading error ±2–3 pixels (~±2 nA, ±0.005 A/m²). Omits overlapping markers and cannot resolve systematic CPP error. Through-origin regression J = I/A_eff gives 0.419 mm² for the subset. Published result remains 0.39 ± 0.09 mm². At 100 nA, J ≈ 0.256 A/m² using the published effective area. Do not transfer calibration between sensor revisions.
- The thesis text has inconsistent collector offset electrode names. Consult the original drawing and qualified hardware documentation rather than translating it into a connection instruction.

## Arts Quantum experiment

T09 Chapter 7 reproduces S24 (DOI 10.1063/5.0015379). Fig.7.3 (printed p.128) shows QCM cross-section and three measurement traces, Fig.7.5–7.6 (printed p.132) distributions and dose/growth relation, Fig.7.7–7.8 (printed p.133) sputtering and refractive-index checks. Appendix 7.A (printed p.131 onward) is a substantive alternative to the standalone journal supplement; byte identity is unestablished.

A15 QC03, 1 Aug 2020, recovered from TU/e as a candidate PDF. Quantum-specific conditions: 100°C, ~19 mTorr, 600 W, 100:50 sccm Ar:O₂, examples 10 W/5 s, 0 W/5 s, 10 W/12 s. Growth per cycle with ion transmission/blocking 78 ± 7% for 10 W/5 s; four-grid effective area 1.16 mm² calculated and three-grid 0.39 ± 0.09 mm² calibrated. General grounded plasma (distinct condition): 600 W, 50 mTorr, ~10¹³ cm⁻² s⁻¹, mean 9 ± 1 eV. Quantum dose transfer from comparable plasma was estimated by authors within a factor of two. Individual raw QCM time series not located; seek author data.

## Cunge angular acceptance

S26 (DOI 10.1063/1.4942892), HAL-01865123; figure text and descriptions recovered, original figure pixels outstanding. Fig.1(a) four-grid analyser, anodised aluminium 300 mm carrier, glass capillary plate; 800 µm sampling holes, reported nickel mesh 50 µm (do not treat as an unambiguous aperture width). 20 mm diameter, 400 µm thick, 55% nominal open area, 25/50/100 µm apertures, aspect ratios 16/8/4. Fig.1(b) square-aperture model; 1(c,d) He IVDF comparisons at 10 mTorr and 750 W ICP/200 W bias versus 400 W ICP/300 W bias, DC offsets about −100/−250 V. Fitted transverse energy scale ~0.27 eV. Fig.3 shows extra low-energy attenuation of stacked plates, possibly charging.

Independent ideal square-aperture reference: b = sqrt(E/T)/R (energy units consistent, R depth/width); conditional transmission [erf(b) − (1−exp(−b²))/(sqrt(pi) b)]². Multiplication by 0.55 yields illustrative total entrance fraction only. Ideal circular aperture: d=L tan θ, area = 2r² acos(d/(2r)) − (d/2)sqrt(4r²−d²) for d<2r, zero otherwise. Planar retarding normal energy E cos²θ. These omit collisions, charging, fringe fields, grid transmission and sheath optics.

## Pulsed ICP and ALE

S30 / A14: Brihoum JVST A 31 020604 (2013), DOI 10.1116/1.4790364, ORO 36578. SE02 note describes independent in-phase RF source and bias at 1 kHz; Ar/He recovery ~50 µs (not 50 ms as printed by mirror); SiCl₄/Cl₂ case reports 15-fold flux reduction at 10% duty relative to CW. The original wiring figure and full article curves remain outstanding. Time-dependent flux and time-averaged IVDF are different observables.

S29 Dittmar Si/Cl₂ ALE: IEEE DOI 10.1109/IITC/MAM57687.2023.10154736; exact bibliographic match and manufacturer B01 p.6, primary conference article/figures outstanding. S28 Dallorto (DOI 10.1116/1.5120414) Fig.4(b), Oxford Instruments System 500 Ar ICP at 5/10/25/40 mTorr, 300 W source and 2 W bias for the pressure series.

## Independent numerical checks

- S14 nominal circular area = 20.019 mm² versus reported 21.5; ideal square mesh fraction (15/(15+10))² = 0.36 versus measured 0.34; product 0.34³ = 0.039304 is an illustrative independent-mesh assumption, not physical acceptance.
- T01 60 dB voltage attenuation ratio 0.001; ideal capacitive reactance at 13.56 MHz for 50 pF and 300 pF ≈234.74 Ω and 39.12 Ω; not a full RF network.
- A11 2.7/0.6 Å/s deposition slopes imply 0.77778 apparent charged deposited contribution, before material/transmission corrections.
- T04 relative area spread 0.09/0.39 = 0.23077. Probe-specific, not a general uncertainty budget.

See original-source locators in [figure_locators.md](figure-locators.md).
