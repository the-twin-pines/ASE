# Source identity and review

Use the [current source lists](sources/README.md) for coverage. Earlier reports, the A4 audit, A7 history, and conversion counts are dated snapshots.

## One record per video

Each `sources/videos/youtube-<id>.md` contains a source link, membership links, review, then metadata. Each manifest records every occurrence of the ID. Matching URL lists preserve the order used for validation. Brakes II positions are the curated A5 list. The A4, engine sensor and wiring collections use local names in the same schema. They do not claim remote playlist identities.

The atomic validator checks metadata, forward membership and review states. The checked Ithon verifier also compares ordered URLs, reverse membership, catalog paths and the synthesis blocks. Original title hints and boundary flags stay intact. The separate review relevance field records decisions about mixed subjects. Review status measures transcript coverage. Five transcript gaps also have observations from individual timeline preview images, explicitly marked and ineligible.

## Text provenance

[transcript-reviews.tsv](sources/transcript-reviews.tsv) binds each reading to its ID, source, extent, language, text fingerprint and digested note. The verification limits differ by source.

- Fourteen A1 acquisitions remain pinned to `e051201d29f6f0993d1541173d57aed305449ac3`. The verifier reads each original git object and recomputes its artifact and caption hashes. The acquisition table records the original attempt, including the twelve misses. The partial CJ Pony Parts record retains this receipt and records a second incomplete text check separately.
- A `web-text` receipt gives the actual source URL in `acquisition_path`. The record binds the URL to the video ID directly or through the publisher’s video thumbnail. The extracted text was trimmed and stored temporarily with a final LF. The SHA-256 includes that LF. The character count excludes it. The archived-artifact field is empty because these texts are not redistributed. Checks compare the declared fingerprint, extent and source against the canonical record. They do not refetch a mutable site, reconstruct unavailable bytes or prove the review took place.
- `transcript-reviewed` means all available text was read. `partial` means material is missing or too fragmentary to rely on. No reading establishes continuous playback or that every utterance was captured. Chapter times, when available, are locating aids. `metadata-only` records have no usable transcript. Missing and partial texts are ineligible.

## Retrieval and repair authority

[catalog.tsv](sources/catalog.tsv) controls eligibility. The [review receipts](sources/reviews.tsv) identify the admitted scope, source edition and location, date, citation, basis and local SHA-256 hashes. Only explicitly listed, separately digested [passages](sources/passages.tsv) enter retrieval. Original captions and complete video records stay out. The historical admissions and `admit.pi` describe an earlier import. Running that writer would replace subsequent work.

Validation is read-only. Tests, archives, work files, examples, reports, Git internals, compiler checkout and resolved symlink targets there are excluded. A consistent set of editable hashes does not establish truth or prove that a repair worked.

[Specification approval](specifications/README.md) separately requires the exact operation and configuration, current OEM or licensed evidence, no conflict and an independent unit check. No real service specification was approved here. The composition gate does not police free prose.
