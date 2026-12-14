---
name: pc-asset
description: Find captioned Patriot Conceptions marketing photos and videos in the Google Drive AI Asset Library.
---

# PC Asset

Use the operator's authorized Drive connector. Scope results to
`AI Asset Library/<workspace>/`, including nested folders. If unavailable,
report the access gap. Keep the library, metadata, ingest and WorkDrive
read-only. Copy selected assets outside the library.

1. Exclude trashed files. Search `fullText` for visible details, marketing uses
   or spoken words in transcript excerpts. Filter by Drive `properties`
   (kind, workspace, year, tags) when available. The local
   `scripts/pc-asset query "smiling family outdoors" --kind image` helper
   only builds a query.
2. For marketing require both `phi_flag=no` and `path_risk=clean-marketing`.
   Verify these even when search cannot filter properties. Exclude unknown
   flags, review or likely-PHI paths and any positive personal or medical
   information warning in the description. Flagged items are for explicitly
   requested internal review only.
3. Return a short list with name, workspace, type, year, tags, rationale and
   authorized link. Use fictional names for examples. Keep raw captions,
   transcripts, personal details, source paths and file IDs out of shared
   messages and tickets. Never commit library assets, metadata or IDs.
   Never print credentials or rclone configuration.
