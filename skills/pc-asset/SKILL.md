---
name: pc-asset
description: Find and pull Patriot Conceptions marketing images and videos from the Google Drive AI Asset Library by folder, caption, and file properties. Use when someone asks for marketing assets, library photos or videos, or a search such as "find smiling families outdoors" or "videos with speech about the surrogacy journey".
---

# PC Asset

Search the read-only **AI Asset Library** on Google Drive. It is a captioned copy of images and videos from Zoho WorkDrive, owned by `patriotconceptions@gmail.com`, at:

`AI Asset Library/<workspace>/<original-path>`

Do not use this skill to run the ingest pipeline, edit metadata, or change Zoho WorkDrive.

## Access

Use the operator's own Google Drive connector or MCP, signed into a Google account that already has access to the folder. If the folder is not visible, stop and ask the operator to get it shared to that account. Do not invent a sharing state.

The library is **read-only**. Never delete, move, rename, or edit files or their properties in place. If a copy is needed, copy it out of the library.

## What is stored on each file

**Drive description** (searchable with `fullText`) is a stitched caption, typically in this order:

- Vision description
- `Visible text: ...` (optional)
- `Brand elements: ...` (optional)
- `Marketing use: ...` (optional; prefer files where this is specific and useful)
- `Transcript excerpt: ...` (optional; video speech, possibly truncated)
- `Tags: ...`
- `Medical/personal info: YES|no - ...`
- `Source: Zoho WorkDrive / <original-path>`

**Drive `properties`** (not `appProperties`) written by the library ingest:

| Key | Values |
| --- | --- |
| `workspace` | Top-level WorkDrive workspace folder name |
| `kind` | `image` or `video` |
| `year` | Four-digit year from the source modification time |
| `phi_flag` | `yes` or `no` (from `contains_medical_or_personal_info`) |
| `path_risk` | `clean-marketing`, `review`, or `likely-PHI` |
| `tags` | Comma-separated tags (truncated) |
| `src` | Short hash of the Zoho path; not the path itself |

The original WorkDrive path is in the description `Source:` line, not a separate property. Fields such as `people_count` and `setting` may appear in the prose description but are not stored as properties.

## Search

1. Locate the folder named exactly `AI Asset Library`. Some connectors only match direct children of a folder ID; if so, search by `fullText` and properties, then keep results whose path is under that folder.
2. Translate the request into a Drive query. Example — smiling families outdoors, marketing-safe stills:

   ```
   mimeType contains 'image/'
   and trashed = false
   and properties has { key='phi_flag' and value='no' }
   and properties has { key='path_risk' and value='clean-marketing' }
   and fullText contains 'smiling' and fullText contains 'family' and fullText contains 'outdoor'
   ```

3. If the connector cannot query `properties`, search `fullText` (the description is indexed) and then drop any result with `phi_flag=yes`, `path_risk` of `review` or `likely-PHI`, or a description line `Medical/personal info: YES`.
4. Optional structured filters: `kind`, `year`, `workspace`, `tags`. For spoken-word video, use `kind=video` and terms that would appear under `Transcript excerpt:`.
5. A helper that only prints a query string (no credentials, no network): `scripts/pc-asset query "smiling families outdoors" --kind image`

Prefer files with a useful `Marketing use:` line and `path_risk=clean-marketing`. Return a short shortlist (name, workspace, kind, year, tags, why it matches, link). Do not dump raw descriptions or transcripts into chat.

Use only synthetic names in examples (for example Dana Whitfield). Do not treat demo or test names as real clients.

## Safety rules

- By default, **exclude** from public or marketing use any file with `phi_flag=yes` (or `Medical/personal info: YES`) or a `path_risk` of `review` or `likely-PHI`. Treat a missing flag as unknown and exclude it too. Only include flagged files if the operator explicitly asks to review them internally, and even then do not paste transcripts, medical or personal reasons, source paths, or file IDs into tickets, Slack, or public places.
- Never commit library files, captions, transcripts, or file IDs to git.
- Do not print tokens, credentials, or rclone configuration. This skill does not need them.
