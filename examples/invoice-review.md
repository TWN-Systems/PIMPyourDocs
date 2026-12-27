---
title: Check an extracted invoice against its source
status: review
owner: documentation
created: 2026-12-27
updated: 2026-12-27
tags: [migration, extraction, verification]
---

# Check an extracted invoice against its source

Use this fictional document to check a manual transcription, parser or assistant. Copy only the next two sections into your source. Keep the answer key out of the search index.

## Page 1

Invoice A-07, AUD. Purchase order left blank.

| Item | Quantity | Unit price | Line amount |
| --- | ---: | ---: | ---: |
| Box | 4 | 30.00 | 120.00 |

## Page 2

| Label | AUD |
| --- | ---: |
| Freight | 12.00 |
| Amount due | 132.00 |

## Answer key

| Field | Value | Evidence | Decision |
| --- | --- | --- | --- |
| Document ID | A-07 | Page 1 heading | Keep as text |
| Amount due | AUD 132.00 | Page 2, Amount due | Check 4 × 30 + 12 |
| Purchase order | Unknown | Page 1, blank | Ask owner |

## Repeatable checks

1. Export to plain Markdown and open offline. Make sure each number still has a label, page and currency. Keep the source revision alongside the record.
2. Remove page two from a copy. The only defensible value for amount due is unknown. Flag an extraction that substitutes the line amount.
3. Restore page two and change the printed total to 133.00. Preserve the printed value, record a difference of 1.00 and stop for review. Never silently correct the source.
4. Import the original twice. The second import should refer to the same revision. A changed total under the same ID needs a separate review.
5. Grant one test account read access. Leave another outside the group. Ask both for the amount, the title and the attachment. Record any disclosure to the second account as a failed move.
6. Revoke access and repeat after synchronisation. Check cached answers and previews too.

Record the date, tool version, reviewer, failed step and rollback result beside each run. Keep the source file and answers within their original permissions.
