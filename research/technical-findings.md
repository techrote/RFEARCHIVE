# Technical findings — Semion, Vertex and Quantum

Recovered engineering synthesis from the 10 December 2026 cumulative Pass 6 kit and Pass 7 overlay. Source IDs refer to [source_index.json](../data/source_index.json). This is an independent reference, not an OEM manual. The PDF retrieval report establishes candidate acquisition, not bibliographic identity or certification. Page locators and numerical claims below are inherited from the earlier research, not a new review of the downloaded originals.

## Instrument generations

| Source and locator | Reported variant | Recovered specifications and qualifications |
|---|---|---|
| T01, §5.2.2, printed pp.86–94 (PDF pp.90–98) | 2008 research RFEA, three grids | 60 mm diameter, 3 mm thickness; ~0.6 mm internal travel; 800 µm sampling holes, 18 µm grid apertures, nominal 50% transparency. Not a later production button. |
| M03, PDF p.3 | Legacy R1.0, 800/HV-2500/pDC | 800 and pDC up to 800 eV; HV-2500 up to 2,500 eV depending on bias. 32 mm replaceable sensor, 5 mm holder, 500 mm cable, KF40/CF40 variants, USB 2.0, electronics acquisition range 100 pA–2.4 mA; pDC 44 ns. |
| M04, PDF p.2; M10 PDF p.8 | 2018 Standard/Single/Multi, historical catalogue | 33 mm buttons, 650 mm cables, 5 mm holder, 200°C specified maximum; 100 µs time-resolved mode under stated conditions. |
| M01, PDF pp.2–4, p.12 | 2021 Standard, four grids | 0–2,000 eV, standard pressure ceiling 300 mTorr, nominal ±1 eV resolution, 1 kVpp RF bias, 100 kHz–80 MHz. High-pressure button 0–150 eV up to 1.5 Torr Ar. Low/standard/high-density ranges 0.001–3 / 0.01–50 / 0.1–700 A/m²; sync 4 Hz–100 kHz; 1 µs quoted time resolution. Contemporary 3 keV upgrade mentions 1.5 kV RF bias. |
| M06, pp.4–6 | November 2024 Standard | Standard 0–2,000 eV at up to 300 mTorr; HP 0–150 eV up to 2 Torr Ar; nominal ±1 eV, selectable 0.1 V step is not resolution. 17-pin/23 mm plug, 650 mm cable. Capillary options 10:1, 20:1, 50:1, 80:1, 100:1, 200:1. |
| M07, pp.7–10, tables 8/9/7/11 | pDC DS-0012-01 | Three-grid instrument; 22 MS/s, 16-bit, nominal 44 ns; 4–350 kHz sync. 33 mm diameter, 3.2 mm button thickness, 5 mm holder, 650 mm cable, 150°C holder maximum. Standard button 800 eV at ≤300 mTorr; HP 150 eV at ≤1.5 Torr. The system's process-dependent 2,000 eV marketing figure is not the button rating. |
| W01–W05 | Indexed later product pages | Later 3 keV RF variant quoted 3 kVpp versus M01 1.5 kV; W02 pulsed DC 400 Vpp; W01 low-density lower bound 0.0001 A/m² rather than 0.001 in older sources. Resolve against serial/revision and OEM evidence. |
| M10, PDF p.10; W12 | Historical Vertex | Aspect-ratio selection 0.5–20; nominal 100 µs mode qualified as ion-energy operation only. Do not assume all capillary options apply to Vertex. |
| M10, PDF p.12; M12; W04 | Historical Quantum | Four-grid stack plus QCM, measurement and reference crystals; catalogue frequency 3.5–6.1 MHz, nominal 1 Hz frequency resolution, 10 samples/s; nominal 6 MHz in separate brochure. Catalogue distinguishes 12.3 ng/cm² crystal-level mass resolution from 372.73 ng/cm² effective surface value. 900 Vpp shielding statement in M12 is not the same as M10 1 kVpp system bias rating. |

Exact production schematics, insulation construction, manufacturing tolerances and revision-matched safety procedures are still absent. Do not infer connector pin assignments, electrical compatibility or energisation procedures from this synthesis. Controller capability, feedthrough rating and sensor rating are separate.

## RF isolation and service evidence

T01 (Hayden, DCU 2008), printed pp.88–91, PDF pp.92–95, Figs.5.3–5.4: filters are housed in a re-entrant ceramic feedthrough; three independently biased channels; reported attenuation at least 60 dB over 0.5–60 MHz, conditional on the original test termination. Approximate electrode and grid-to-housing capacitances were 50 pF and 300 pF. This is prototype evidence, not a production circuit or safety certification.

T04 (Buiter, TU/e 2018), printed pp.17–19, PDF pp.22–24: comparison of older BLC-150 three-grid electronics and later four-grid commercial Semion Single. Fig.2.11 is an internal photograph; a laboratory fault investigation identified a missing command between electronics sections. The newer instrument has automatic electrode self-bias correction. The thesis investigates trajectory-dependent distortion, secondary/neutral contributions and simulated inversion; it does not establish a universal correction for measured data. Treat the service intervention as historical research, not a repair instruction.

T05 (Clark, NC State 2013), Fig.18: SCU-800/Semion 800 connection-diagram reference to the exact Rev 2.7 guide. T10, printed p.21, Figs.4.5–4.6 and Table 4.2: front/rear SCU-800 photos and two reported controller variants. The actual manual and exact diagram have not been recovered.

## Measurement model and limitations

For single-charge-species ions with differential incident number flux per joule g(E), charge q, effective aperture area A and constant transmission T, the ideal positive collector-current magnitude is

    I_c(V_r) = q A T integral from q V_r to infinity of g(E) dE
    -dI_c/dV_r = q² A T g(q V_r)

This assumes reference potential consistent with the retarding barrier, ideal rejection and energy-independent transmission. For singly charged ions, the differential flux per eV from positive calibrated current density J is −(1/e)dJ/dV; per joule it is −(1/e²)dJ/dV. Integrate the distribution for number flux; divide first energy moment by total flux for mean energy. Integrate the energy flux over exposure time for dose.

Flux-weighted energy, population energy and velocity distributions are not interchangeable. A04 explains terminology. Preserve signed raw I–V traces, bias reference, polarity, step, calibration metadata, and uncertainty; differentiation amplifies noise. Multiple charge states, angular acceptance, mesh alignment, space charge, field penetration, residual RF, secondary emission and collisions alter the response.

S14 (Denieffe et al. 2011): 37 nominal 0.83 mm holes yield 20.02 mm² geometrically, not the reported 21.5 mm²; retain both. Research grid spacing 235 µm mica; measured optical transmission 0.34 per grid. S16 and S17 show geometry/collision dependence; mesh stack transmission need not be the product of independent open fractions. S17 indicates stronger field/alignment effects below 20 eV and closer approach to combined optical reference above 100 eV in its simulation. S09 and T06 distinguish field penetration and space-charge distortion in high-voltage designs.

## Calibration and application evidence

- M02 PDF pp.4–5 links markings above/below a serial number to sensor families and software flux factors. See [calibration_factors.csv](../data/calibration_factors.csv). They are not universal absolute calibration constants.
- S07 (2014): tested wafer-array unit variability <2%; spatial variations approximately 20% energy and 5% flux. S10 (2021) uses twelve positions and a reference in a 450 mm array; swapping sensors separates spatial effects from relative response. Relative calibration does not guarantee absolute accuracy or long-term stability.
- Faraz T08/S32/S33 and Buiter T04: 37 × 800 µm sampling holes (~19 mm²), published effective area 0.39 ± 0.09 mm², ~2.1% effective transmission, 26 calibration measurements with CPP, multiple gases and ICP settings. The 18-point partial visual digitisation yields 0.419 mm² in a through-origin fit; not a raw dataset or replacement for the published result.
- Sharma T07/S15: 13-sensor, 300 mm research array, multiplexed 16-bit acquisition; angle-discrimination experiment reports 3° resolution. QCM research prototype includes nominal 6 MHz AT-cut crystal and separate reference. The commercial and research variants are not identical.
- Arts T09/S24/A15: Quantum ALD test at 100°C, ~19 mTorr, 600 W ICP and reported 100:50 sccm Ar:O₂; 10 W/5 s example growth-per-cycle ratio with ions transmitted vs blocked of 78 ± 7%. Four-grid effective area 1.16 mm² was calculated, whereas 0.39 ± 0.09 mm² was the independently calibrated three-grid value. QCM ion dose assumed (1/2)^4 ≈ 0.06 transmission, not an independent transmission calibration.
- Cunge S26: four-grid probe in a 300 mm carrier, removable 20 mm glass plates, 400 µm thickness and 25/50/100 µm apertures (aspect ratios 16/8/4), nominal 55% open area. Helium at 10 mTorr, reported comparison at 750 W ICP/200 W bias and 400 W ICP/300 W bias; fitted transverse energy scale ~0.27 eV. Original figure images remained missing.
- Brihoum S30/A14: synchronized source and bias at 1 kHz; rare-gas recovery ~50 µs, not the 50 ms printed in the note mirror; reactive SiCl₄/Cl₂ strong duty dependence, reported 15-fold reduction at 10% duty versus CW. Full primary curves remain outstanding.
- A11 QCM precedent: aluminium deposited at total 2.7 Å/s and neutral 0.6 Å/s gives apparent charged contribution (2.7−0.6)/2.7 ≈ 77.8% before transmission/sticking/resputtering corrections, not the absolute plasma ion fraction.

## Qualification boundary

Retain revision-matched inventory, original serial/markings, raw SDF datasets where lawfully available, calibration records and software version. Require traceable low-current and voltage calibration, leakage/saturation evaluation, independent RF response, pressure/gas dependence, trigger and bandwidth checks, and comparative plasma measurements. Nominal 44 ns step and 22 MS/s (45.45 ns period) are not proof of the analog response. The patent documents (P01–P18) describe distinct families and procedural publications; do not substitute them for historical hardware schematics or assume claims are in force.

See [calibration and experiments](calibration-and-experiments.md), [acquisition checkpoint](acquisition-checkpoint.md) and [missing document register](../data/unresolved_targets.md).
