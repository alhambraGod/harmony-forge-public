# Paper D: evidence-localized music criticism

Start with the [public / arXiv PDF](<pdf/Evidence-Localized and Calibrated Music Criticism - A Research Protocol for Verifiable Feedback - public.pdf>) (7 pages) or the [NeurIPS-format PDF](pdf/neurips.pdf) (14 pages, including the venue checklist). Both editions use the NeurIPS 2026 preprint format and list **Xuhua Zhang**<sup>1,2</sup> with <sup>1</sup>Zhongguancun Academy, Beijing, China and <sup>2</sup>Zhongguancun Institute of Artificial Intelligence. The contact email is [zhangxuhua@zgci.ac.cn](mailto:zhangxuhua@zgci.ac.cn). This paper remains an unexecuted research protocol.

## Directory layout

```text
d_grounded_critic/
  README.md                 Entry point and working instructions
  source/                   Editable LaTeX sources
    main.tex                Shared paper; public edition by default
    neurips.tex             Wrapper that enables the checklist
    checklist.tex           Official questions and completed answers
    neurips_2026.sty         Unmodified official style copy
  pdf/                      Final reading copies
    <paper title> - public.pdf
    neurips.pdf
  research/                 Research plan
    protocol.md
  build/                    Ignored, reproducible compiler output
    public/                 Public-edition auxiliary files and logs
    neurips/                NeurIPS-edition auxiliary files and logs
```

Edit [source/main.tex](source/main.tex) for shared content. The official style is retained unchanged. Shared bibliography and preamble remain at [papers/references.bib](../references.bib) and [papers/preamble.tex](../preamble.tex). The [research protocol](research/protocol.md) describes the proposed experiments and their scope; it does not report completed empirical results.

## Rebuild and package

For a public build, extract the [edition bundle](../../deliverables/README.md) and compile the standalone source for this paper using the [reproduction guide](../../docs/REPRODUCIBILITY.md).

In the access-controlled development checkout, run these commands from the repository root.

```bash
.venv/bin/python scripts/build_papers.py
.venv/bin/python scripts/package_paper_editions.py
```

The builder writes auxiliary files and compiler logs under `build/<edition>/`, then copies only the verified final PDFs into `pdf/`. It checks citations, bibliography stability, page counts and consistency of scientific text between editions. Use this builder to keep `source/` free of compiler output. All four papers use the same directory organization.

The export script creates self-contained source folders in the two [delivery bundles](../../deliverables/README.md), so exported papers do not require this repository's shared-folder layout. No experiments or model training are rerun by building or packaging the papers.

## Earlier locations

The public reading copy is now `pdf/Evidence-Localized and Calibrated Music Criticism - A Research Protocol for Verifiable Feedback - public.pdf`. The earlier `main.pdf` and `pdf/public.pdf` locations refer to that edition. The current checklist PDF, editable source and protocol remain at `pdf/neurips.pdf`, `source/main.tex` and `research/protocol.md`.

The [4 November path map](../../review/2026-11-04/bcd-layout-path-map.json) records the earlier directory migration, and its [pre-move archive](../../archive/2026-11-04-before-bcd-layout/README.md) preserves the original files. The [7 November archive](../../archive/2026-11-07-before-public-authors/README.md) preserves the files before the public author and filename update. Historical reviews and experiment snapshots retain their original paths and hashes.
