# Archive recovery and preservation

The earlier research was recovered from seven cumulative kit artifacts dated 10 December 2026:

- Impedans_RFEA_Reference_Recovery_Kit.zip
- Impedans_RFEA_Reassembled_Archive.zip
- Impedans_RFEA_Expanded_Archive_Pass3.zip
- Impedans_RFEA_Bibliographic_Recovery_Pass4.zip
- Impedans_RFEA_Targeted_Recovery_Pass5.zip
- Impedans_RFEA_Pass6_Original_PDF_Retrieval.zip
- Impedans_RFEA_Pass7_Retry_And_Validation.zip
- pdf_retrieval_report.json (separate local retrieval report)

Pass 6 is a cumulative kit, with preceding HTML indexes/manifests and detailed research supplements, machine-readable parts/specification registers, plot digitisation, experiment benchmarks, source and PDF target manifests, and retrieval utilities. Pass 7 is an overlay for the same local directory: audit scripts, failure register and additional candidates. It is not an original-PDF collection.

## Importing the exact kits

The live GitHub connector can write text files but the recovered binary ZIP files are in the chat file environment. The repository therefore contains a reconstructed searchable projection of the findings, not all verbatim historical kit files. The accompanying consolidated recovery ZIP preserves the original kits and an extracted Pass 6 + Pass 7 working copy, plus the actual retrieval report. To import the historical files verbatim, extract the consolidated package, copy its archive directory into the clone of this repository as `archive/legacy` (retain filenames and checksums), inspect the diff and commit. No PDF candidate binaries are included in the consolidation.

To resume the actual previous acquisition run, use the local directory that contains the original 58 candidate PDFs (or restore it from the owner's backups), and apply the recovered Pass 7 overlay in that directory. The earlier validation scripts check candidate files and log discrepancies; check title, revision, page count and completeness independently. Do not rerun a retrieval or overwrite a candidate merely because a link is stale. No fresh downloads have been attempted in this repository recovery session.

## Provenance rules

The historical report is preserved as parsed JSON; its byte formatting was normalised on ingestion, so its repository file hash is not the hash of the original file. The consolidated ZIP retains the original bytes. The source index combines the 95 reported PDF targets, Pass 6 direct and landing URLs, and 25 additional references. It is a compact projection, not a replacement for the complete legacy source manifests. Numerical findings and partial plot digitisation are labelled as such. This archive is private research support, not a service manual or a certification of electrical safety.
