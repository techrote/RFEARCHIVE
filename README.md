# RFEARCHIVE

Research archive for Impedans Semion retarding field energy analysers (RFEAs), related Quantum ion/neutral deposition diagnostics, and the supporting research literature.

## Recovered PDFs and original research kits (14 December 2026)

The document binaries are in the [private recovered-corpus release](https://github.com/techrote/RFEARCHIVE/releases/tag/recovered-corpus-2026-12-14), not in the Git tree. A plain clone gives you the indexes and research notes, but not the source documents.

| Download | Contents |
| --- | --- |
| Original 58 PDFs | Exact original Pass 6 files; all 58 paths, byte lengths and SHA-256 hashes match the historical acquisition manifest (209,775,065 PDF bytes). |
| Pass 7 verified additions | The 12 PDFs recovered in the 13 December retry, kept separate from the original collection. |
| Other PDFs and addenda | Separate saved brochures, slide deck, papers and user-supplied renditions. These are listed individually or in their original addendum ZIPs. Different versions and renditions have not been merged or substituted. |
| Research kits, reports and checksums | Historical recovery kits and machine-readable verification records. These are not substitutes for the original PDFs. |

- [Release asset index and SHA-256](data/corpus_assets.csv)
- [Every recovered PDF member: asset, path, bytes and SHA-256](data/corpus_pdfs.csv)
- [Pass 7 recovery notes](research/pass7-local-retry-2026-12-13.md)
- [Later edition and provenance checks](research/semion-edition-and-sharma-audit-2026-12-13.md)

With GitHub CLI authenticated to an account with access to this private repository:

```sh
gh release download recovered-corpus-2026-12-14 -R techrote/RFEARCHIVE -D rfearchive-corpus
```

The Semion installation and user guide **Rev 2.7** remains unlocated. Related manuals, slide decks and brochures are not replacements for it. The 4TU exports remain linked in the edition audit rather than packaged with the PDFs.

## Historical baseline: 10 December 2026 recovery campaign

The recovered Pass 6 cumulative kit contains 120 source records and 95 PDF targets; 64 targets had direct PDF candidates (73 distinct URLs). The subsequent local retrieval report records 58 candidate downloads, 36 unresolved targets and one unlocated manual. The candidate downloads total 209,775,065 bytes (200.1 MiB). All 58 reported SHA-256 hashes are distinct; eight of eight distributor-hosted Optixs documents were retrieved. These are historical reports, not new downloads or individually verified publication identities.

Pass 7, delivered at 18:08 UTC, is a retry/validation overlay, not a completed PDF corpus. At that checkpoint, the full PDF collection was not attached to the research conversation. The original binaries have since been recovered and verified, as described above. The highest-priority missing original is the **Semion RFEA System Installation & User Guide, Revision 2.7 (60 pages; approval date printed 12-08-12)**.

## Start here

- [Complete source index (CSV)](data/source_index.csv) / [JSON](data/source_index.json) — all 120 source identities and original URLs, including the 95 PDF targets and 25 other references.
- [Research findings](research/technical-findings.md) — revision-specific instrumentation, measurement interpretation and evidence boundaries.
- [Acquisition checkpoint](research/acquisition-checkpoint.md) — recovery history, original bundles and next priorities.
- [Historical retrieval report](data/pdf_retrieval_report.json) — recovered record of the local download run, including URL, file path, bytes, hash and failures.
- [PDF target inventory](data/pdf_inventory.csv) — machine-readable index derived from that report.
- [Unresolved targets](data/unresolved_targets.md) — actionable outstanding-document register.
- [Calibration and experiments](research/calibration-and-experiments.md) — published calibration evidence, partial digitisation, experimental conditions and model assumptions.
- [Figure and page locators](research/figure-locators.md) — key original-source locations.
- [Historical part numbers](data/parts.csv), [nominal calibration factors](data/calibration_factors.csv), [digitised plot subset](data/faraz_figure_S1_partial_digitization.csv).
- [Pass 7 retry URLs](data/pass7_additional_urls.json) — 29 additional URL candidates for 16 targets; not freshly verified.
- [Archive checksums](data/legacy_archive_receipt.json) — all seven original research kit receipts, separate consolidated download and integrity checks.
- [Archive recovery notes](research/archive-recovery.md) — scope of the recovered kits, source preservation and local verification procedure.

## Evidence policy

Keep original source identity, publication revision, retrieval URL, SHA-256 and page-level provenance separate. A successful PDF signature or hash does not establish that a file is the correct paper or manual. In particular, historical sensor dimensions and operating limits are not interchangeable with modern production variants. Mark hypotheses, derived calculations, source-indexed claims and verified originals separately. Do not invent schematics, connector assignments, firmware or specifications. Do not redistribute third-party full text unless the rights permit it.

This repository is a research index and engineering reference, not an official Impedans manual or a certified service/calibration procedure.
