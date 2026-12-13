# Semion edition audit and primary-source leads

13 December 2026. Compared page counts, visible text and original binary hashes where accessible. Historical Pass 6 and Pass 7 manifests remain unchanged.

| Source | Disposition |
| --- | --- |
| [Scribd presentation](https://www.scribd.com/document/646350057/Semion-Technical-Presentation-2) | Same 14-slide January 2021 edition as **M01**: date footer, four-grid/2 keV standard and separate 3 keV upgrade, high-pressure-button table and slide order match. Scribd binary identity not tested. The archived vendor original is 1,043,838 bytes, SHA-256 `3eaeb385b8a88ab8673439fed960ba54aadf3dc0dd68badaa13d1647f451360a`. |
| [Hopkins, PAG 2013](https://nccavs-usergroups.avs.org/wp-content/uploads/PAG2013/PA2013_11Hopkins.pdf) | **New, distinct 46-slide primary deck**, *Evolution of RFEA Measurements at the Substrate*, not the 2011 deck. 1,674,130 bytes; SHA-256 `b1bb9300046dfc039e8693710ee80606bed873174be7af5b531393b4d378a877` absent from historical inventory. PDF pp.2–6 document the system/stack diagrams and illustrate the 32 mm button in a 300 mm holder; pp.13–17 document historical spatial assemblies. These are not revision-controlled production drawings. |
| [Hopkins, PAG 2011](https://nccavs-usergroups.avs.org/wp-content/uploads/PAG2011/2011_11impedans.pdf) | Same presentation as the 30-page attachment and existing **M08**. Public 2,841,189-byte copy is an exact match to archived SHA-256 `2166ff29c8b95b3947ce8741590480047ca072131460492b35fa9adedf89a53e`; no separate hash claim for the attachment copy. |
| [Lütke Stetzkamp et al. 2021](https://doi.org/10.1088/1361-6463/abf8f1) | The owner's 17-page attachment is the same paper as the DNB source already cited in the [follow-up](primary-sources-followup-2026-12-13.md), but was not listed in the historical PDF inventory. Fig. 1 reprints one S01 plot; not S01 itself. Ref. 39 explicitly cites the **Rev. 2.5** manual. |
| [Semion Standard, November 2024](https://new.impedans.com/wp-content/uploads/2025/01/Semion-Standard-Technical-Presentation.pdf#page=17) | Different, with indexed first-party slide text; direct binary retrieval still failed. Neither the Scribd copy nor Hopkins's presentations fill M06. |

The verified Hopkins 2013 deck and the [2026 ARCNL analyzer study](https://ir.arcnl.nl/pub/583/00420publishedVersion.pdf) were preserved as unchanged PDFs in the privately delivered `RFEARCHIVE-primary-source-addendum.zip`. ARCNL PDF: 3,612,232 bytes, SHA-256 `4fb8bf25b3317419a39c94620359cb9bc539bb082d3a22e2d86c5cf84ea0bf6b`. ZIP: 3,941,170 bytes, SHA-256 `ac41f854d8c3169b087da68032fd7dc1f7244ce80e2fc423f586c0882b6e2689`.

## Rev. 2.7: citation verified, manual not recovered

[David Hamilton Clark's 2013 NC State thesis transcript](https://manualzilla.com/doc/5971200/abstract-clark--david-hamilton.-ion-energy), ref. 19 on printed p.57, identifies the Impedans *Semion RFEA System Installation & User Guide*, revision 2.7, approved date printed as `12-08-12`, 60 pages. The source does not establish the day/month order. The separate Rev. 2.5 citation is not a conflict or a substitute. The best offline sources remain the original installer/help files, acquisition PC or media. T05 is not yet held as the complete original thesis PDF; a transcript is not an authoritative wiring reference.

## Distributor copy, newer data, and Sharma

- [Optixs DS-0012-01](https://www.optixs.cz/upload/files/7109) is the already archived M07, exact SHA-256 match. Page 6 is useful for **part-number-specific** density/pressure/material identification (e.g. `02-0595-01` is the anodized-aluminium, high-pressure, standard-density pDC button), not dimensions or compatibility with another variant. The recovered Optixs DS/BR series and CCR Semion 2500 remain the best distributor-sourced examples in this sweep; no new distributor manual or installer binary was verified.
- The available [Shailesh Sharma thesis](https://doras.dcu.ie/21542/1/Thesis_13210397.pdf), exact T07 hash, covers the 2015 angular analyzer in Chapter 4 (PDF p.74 onward) and the 2016 combined RFEA/QCM in Chapter 5 (PDF p.99 onward). Its bibliography distinguishes the [2014 wafer-spatial paper](https://doi.org/10.1063/1.4870900), [2015 angular paper](https://doi.org/10.1063/1.4934808), and [2016 RFEA/QCM paper](https://doi.org/10.1063/1.4946788). That is useful technical coverage even though the standalone S15 publisher PDF remains unresolved. No later relevant publication could be confidently attributed to the same Sharma in this search; unrelated same-name results were excluded.
- A more recent example **not by Sharma** is [de Jong et al., APL 129, 181906 (2026)](https://doi.org/10.1063/5.0351504). Its [4TU dataset](https://data.4tu.nl/datasets/70b1d4bf-96a1-4856-937e-fc9b5b0e7630/1) has six time-averaged Semion voltage sweeps, containing measured current and exported derivative, for one gas/pressure/power condition across grounded and five bias cases. Actual files and README were downloaded and checked against all seven catalogue MD5s. They are usable export/derivative/regression examples, not absolute calibration or proof of replacement-puck equivalence. Link rather than republish the data (CC BY-NC 4.0).

### 4TU input hashes (file, bytes, SHA-256)

`README.txt 1691 581e2653324b762bce1acb276bee58717b815d6e4e2e56fd0e8a8c83d3cbbbc9`

`10sccmH2_20sccmN2_300W_10mTorr_115eV.csv 3475 ff12b64c976e3150d661b0a52362852698f09c637cbdb16f04153fa184f64c64`

`10sccmH2_20sccmN2_300W_10mTorr_35eV.csv 3541 9c2ba5e5b902469ff5974291762c1e2a556d9d54719eda7b40aeeb50cf694843`

`10sccmH2_20sccmN2_300W_10mTorr_55eV.csv 3526 cd90a34355859977e0a93df30119d199f83bb48333425241f25c2fdc3a25faa0`

`10sccmH2_20sccmN2_300W_10mTorr_75eV.csv 3518 e8df551984641d8a317b300f9743b308d005906f04019dcd38de0a0401e25fa6`

`10sccmH2_20sccmN2_300W_10mTorr_95eV.csv 3521 9eb6c3541181bf4c27f8630b2c641aace378288ca551166782f1564073df87e9`

`10sccmH2_20sccmN2_300W_10mTorr_grounded.csv 3561 7f991170408deb1aecc283d4a1e31228ac41bc72de5b3dffdb9b0a2ab5a3678b`

## Two subsequent owner-supplied PDFs

- **Denieffe et al., 2011:** the 339,951-byte, nine-page circulation copy contains the same work as existing S14 (589,018 bytes in the historical archive); retain as a separate rendition rather than counting a new paper or replacing the archived copy. See [Ulster record](https://pure.ulster.ac.uk/files/11238419/0022-3727_44_7_075205.pdf). The separate grid-current measurements complement the optical-overlap test, but are not a commercial revision drawing.
- **Ghosh et al., EPS 2015 P2.172:** new to the historical inventory. The four-page attachment matches the proceedings paper [A novel gridded retarding field energy analyzer for IEDF measurement](https://info.fusion.ciemat.es/OCS/EPS2015ABS/pdf/P2.172.pdf#page=1). Page 2 Fig. 2 is a dimensioned assembly; page 3 Fig. 3 compares collector-current traces. This is an independent helicon-plasma research analyzer, not an Impedans variant or a drop-in Semion stack. Attachment held privately (1,505,741 bytes as shown by Library); both direct proceedings download routes returned HTTP 503 in this pass, so no upstream byte identity claim.
