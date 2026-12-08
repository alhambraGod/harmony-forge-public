# Repository-link review

Reviewed 7 November 2026. Scope: adding the project repository to all four manuscripts and both editions, preservation of manuscript content, PDF link integrity, layout, and delivery bundles. No research novelty or empirical-readiness reassessment was performed.

The addresses and hashes below describe the 7 November release. The current manuscripts and downloads are in [harmony-forge-public](https://github.com/alhambraGod/harmony-forge-public).

## Outcome

Passed. Each manuscript now contains a **Code availability.** paragraph before its references, identifying the project repository as `https://github.com/alhambraGod/harmony-forge`. The HTTPS address corresponds to the configured Git `origin` (`git@github.com:alhambraGod/harmony-forge.git`). This review verifies the PDF link target and project configuration; it does not establish anonymous remote availability or synchronization of the current local manuscripts/code to GitHub.

| Paper | Public pages | NeurIPS pages | Repository-link page in both editions |
|---|---:|---:|---:|
| A | 9 | 16 | 7 |
| B | 7 | 14 | 6 |
| C | 7 | 14 | 6 |
| D | 7 | 14 | 6 |

## Content and visual inspection

- Independently compared the four current LaTeX sources with complete pre-edit captures. Removing only the new three-line repository paragraph restores each source byte for byte. Scientific text, methods, equations, results, references, author blocks, and existing availability qualifications remain unchanged.
- Checked all eight rebuilt PDFs against the captured 88-page baseline. Only A page 7 and B/C/D page 6 changed in each edition: eight changed pages in total. All other 80 pages retain their exact 108 dpi pixel hashes. Page counts are unchanged.
- Rendered and individually viewed all eight changed pages at 108 dpi. The paragraph heading and complete visible URL fit within the text area, with readable spacing and no new clipping, overlap, missing glyph, or extra blank page.
- Confirmed exactly one visible repository URL per PDF and a PDF link annotation whose URI exactly equals the HTTPS repository address. The clickable regions lie inside their pages.
- Public editions still omit the venue checklist; NeurIPS editions retain it. Existing public author names, affiliations and title-based filenames are preserved.
- The link is explicitly labeled as the project code repository. Existing manuscript statements continue to distinguish A's local experiment artifacts and B/C/D's unexecuted research protocols from an asserted complete public release.

## Build and delivery checks

- Verified all eight build-manifest source/PDF records and every recorded dependency hash against the current files.
- Verified both ZIP hashes, all 56 ZIP entry payloads and CRCs, both unpacked inventories, all included-file hashes, and all delivered PDFs against the corresponding reviewed workspace PDFs.
- Verified all 42 delivered source files against the isolated export build folders. All eight exported sources contain the repository paragraph. Independently compared the compiled standalone PDFs with workspace PDFs: all 88 pages match in extracted text and 108 dpi pixels.
- Current workspace PDF hashes still match the files used for visual inspection.

## Reviewed PDF hashes

| Paper | Edition | SHA-256 |
|---|---|---|
| A | public | `4c6bd213d320daa4c08a70adbd351184b861e5a66d80a99a0c14aaee7bb8b461` |
| A | neurips | `82af45180c774a0875ce0dece6ce2a7651d6d84cb1c23e113f1ad5ce844d5a53` |
| B | public | `53487d02e3c50e15ef6c431b01df9aa41ee48fdb09ade9a4fdd7caad26c30f63` |
| B | neurips | `411bb445e708c8309b1d50dbf552c375a21410cc646c470aa82c89484992110b` |
| C | public | `d56cfcff23e492e596ee84d635baec999a02e2340af0493ed7d7da0da3e31ca6` |
| C | neurips | `20c776d6300beb99071717649a7917e79302bf9afbdc94dd30c78fc038cfdeb3` |
| D | public | `6395a008fc8b7d66c0d412e5dc1fcfd51b23692ef09fdefca07f705c8b11424c` |
| D | neurips | `61b8b3d04288cdbd21953ac53e31e2d22473b5113af2fad8b6d4ab20b424bdcb` |

No blocking issues found. This task did not push local changes, upload papers, publish a release, train models, or execute new scientific experiments.
