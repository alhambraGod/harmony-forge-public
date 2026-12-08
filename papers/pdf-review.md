# Manuscript PDF inspection record

Inspected 8 December 2026. The four manuscripts use the [APS first page](demo/APS.pdf) as their byline reference. All eight PDFs display **Xuhua Zhang**<sup>1,2</sup>, <sup>1</sup>Zhongguancun Academy, Beijing, China, <sup>2</sup>Zhongguancun Institute of Artificial Intelligence, and [zhangxuhua@zgci.ac.cn](mailto:zhangxuhua@zgci.ac.cn) on four centered lines. Both editions use the official NeurIPS 2026 preprint style. [Paper index](README.md) · [Official NeurIPS template](vendor/neurips_2026.tex)

| Manuscript | Main-text pages | Public PDF pages | NeurIPS-format PDF pages | Checklist starts on page |
|---|---:|---:|---:|---:|
| A. Temporal grouping | 7 | 9 | 16 | 10 |
| B. Multitrack intervention | 6 | 7 | 14 | 8 |
| C. Tone and alignment | 6 | 7 | 14 | 8 |
| D. Grounded criticism | 6 | 7 | 14 | 8 |

## Page and link checks

- Compared the title-page type to the APS PDF. The name and affiliations use bold Nimbus Roman at 9.96 PDF points. The 6.97-point markers sit 3.62 points above the text baseline, after the name and before each affiliation. The email uses 8.97-point Computer Modern typewriter. The official template sets the title and abstract heading.
- Compared the actual public and NeurIPS-format PDFs page by page in PyMuPDF. Each pair has identical extracted text and rendered pixels on every public-edition page, covering 30 shared pages across the four papers. Each longer edition appends seven pages containing all 16 checklist questions and justifications.
- Checked all eight PDFs for on-page word bounds, replacement glyphs and unresolved citation markers. Each first page contains exactly one email link, and its clickable rectangle overlaps the visible address. The public repository link is clickable on page 7 of A and page 6 of B, C and D. Each link overlaps the printed address and resolves within the PDF to the full public URL. [Public manuscripts and reproduction notes](https://github.com/alhambraGod/harmony-forge-public)
- Compared all 88 pages with the preceding release at 108 dpi. The extracted text and rendered pixels matched on 79 pages. The eight availability pages contain the updated repository address and access statement. Page 15 of A’s NeurIPS-format edition also clarifies access to research assets in the checklist. The four canonical manuscript sources changed only in the availability paragraph.
- Checked each workspace PDF against its distributed copy and the corresponding ZIP member. The two edition ZIPs passed CRC checks, and their source members matched the unpacked exports. The packaging build separately compiled the eight standalone source exports and compared their text and rendering with the corresponding workspace PDFs. [Build manifest](build-manifest.json) · [Distribution manifest](../deliverables/manifest.json)

## Earlier inspections

The November records retain the hashes and results for the earlier public author block and the addition of the project repository link. [7 November author review](../review/2026-11-07/public-author-review.md) · [7 November repository-link review](../review/2026-11-07/repository-link-review.md)
