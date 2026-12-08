# Public-author and filename review

Reviewed 7 November 2026. Scope: the four public reading editions, their author metadata and filenames, preservation of scientific content, the unchanged NeurIPS editions, and current delivery bundles. This is a formatting and artifact-integrity review; research novelty and empirical readiness were not reassessed. No model training or experimental forward passes were performed.

## Outcome

Passed. Each public first page now displays **Xuhua Zhang** on the first author line and **Zhongguancun Academy** on the second line, centered in the existing official NeurIPS preprint typography. No email address or additional institutional affiliation was introduced. Each public PDF uses the complete displayed title, with subtitle line breaks joined by ` - `, followed by ` - public.pdf`.

| Paper | Current public PDF | Pages | Pages changed from baseline | Current SHA-256 |
|---|---|---:|---|---|
| A | [Temporal Grouping as a Locality Prior in Causal Music Models - public.pdf](<../../papers/a_structure/pdf/Temporal Grouping as a Locality Prior in Causal Music Models - public.pdf>) | 9 | 1, 7 | `a810a8eaf51185ebb7f053eb0e8bdf8d59ba224021b14f04c8ffa95cea8acb21` |
| B | [Intervenable Multi-Track Music Generation with Shared Structural Conditions - A Research Protocol - public.pdf](<../../papers/b_intervention/pdf/Intervenable Multi-Track Music Generation with Shared Structural Conditions - A Research Protocol - public.pdf>) | 7 | 1, 2, 6 | `a6d15ea553b551ac0b1a3b9c9680a91fcc1da6d7daa75183c54bff273dae3561` |
| C | [Contextual Tone and Variable-Length Alignment for Singable Lyrics and Melody - A Research Protocol - public.pdf](<../../papers/c_singability/pdf/Contextual Tone and Variable-Length Alignment for Singable Lyrics and Melody - A Research Protocol - public.pdf>) | 7 | 1, 2, 6 | `37266176fdee31f8c1e826c2dbd6f41fc39728bdddfbfd6ebb52ec2808f8439a` |
| D | [Evidence-Localized and Calibrated Music Criticism - A Research Protocol for Verifiable Feedback - public.pdf](<../../papers/d_grounded_critic/pdf/Evidence-Localized and Calibrated Music Criticism - A Research Protocol for Verifiable Feedback - public.pdf>) | 7 | 1, 6 | `a18647eb427fdf7a35a4de17f7a6c02f8f78ce3022619670783971bde1f11679` |

## Visual inspection

The pre-edit baseline captured all eight PDFs' text and 108 dpi pixel hashes, along with the four complete manuscript sources. The final public PDFs have 30 pages in total. Ten pages changed: A pages 1 and 7; B pages 1, 2 and 6; C pages 1, 2 and 6; D pages 1 and 6. The other 20 public pages retain their original pixel hashes.

All ten changed pages were rendered at 108 dpi and individually inspected, along with each paper's final page, for 14 inspected page images. The two-line author blocks are legible and aligned. The B/C page-two table and text reflow is clean. No new clipping, overlap, missing glyph, margin problem, broken equation, or extra blank page was found. Disclosures no longer state that the public author identity or affiliation is unconfirmed. Public versions contain no conference checklist. The page counts remain A: 9; B/C/D: 7 each.

## Source preservation and edition separation

- For each paper, removed the two new default metadata declarations, restored the author header from the NeurIPS wrapper, and substituted the wrapper's original disclosure sentence. The resulting complete source matched the captured pre-edit source exactly. Thus the scientific prose, methods, equations, results, limitations and references were not edited by this change.
- Independently compared all four rebuilt NeurIPS PDFs with the captured baseline: all 58 pages retain exactly the same extracted text and 108 dpi pixels. Their author placeholders and disclosures remain as before. PDF binary hashes may change with compilation metadata.
- Confirmed all four public PDFs are English-only under the CJK/replacement-character scan and display the requested author and affiliation. Their stored hashes still match the files that were visually inspected.
- Each workspace `pdf/` directory contains exactly its newly named public PDF and `neurips.pdf`; no stale `public.pdf` remains.

## Build, export and link checks

- Independently verified all eight build-manifest source/PDF entries and every recorded dependency hash against the current files.
- Verified both delivery ZIP hashes, all 56 ZIP entry payloads and CRCs, all delivery-manifest file hashes, and each delivered PDF against the current workspace PDF. The public delivery directory and ZIP use the same four complete-title filenames; the NeurIPS filenames remain unchanged.
- Verified each delivered source file against the corresponding isolated export build folder. Compared the eight independently compiled export PDFs against workspace PDFs: all 88 pages match in both extracted text and 108 dpi pixels.
- Checked 126 local links across ten current index, review, delivery and per-paper guides. No broken local link was found.

No blocking issues found. Existing empirical status is preserved: A remains an empirical working draft and B/C/D remain research protocols.
