# Harmony Forge: English research manuscripts

Updated 8 December 2026. The active manuscript package is English-only. The papers use the unmodified official **NeurIPS 2026** style in **preprint** mode, which does not indicate acceptance or a completed submission. The earlier generic two-column drafts are preserved outside this package in the [revision archive](../archive/2026-11-04-pre-neurips-revision/README.md).

| Manuscript | Public / arXiv PDF | NeurIPS-format PDF | Research record |
|---|---|---|---|
| A. Temporal Grouping as a Locality Prior in Causal Music Models | [9 pages](<a_structure/pdf/Temporal Grouping as a Locality Prior in Causal Music Models - public.pdf>) | [16 pages](a_structure/pdf/neurips.pdf) | [Empirical working draft](a_structure/research/protocol.md) |
| B. Intervenable Multi-Track Music Generation | [7 pages](<b_intervention/pdf/Intervenable Multi-Track Music Generation with Shared Structural Conditions - A Research Protocol - public.pdf>) | [14 pages](b_intervention/pdf/neurips.pdf) | [Unexecuted protocol](b_intervention/research/protocol.md) |
| C. Contextual Tone and Variable-Length Alignment | [7 pages](<c_singability/pdf/Contextual Tone and Variable-Length Alignment for Singable Lyrics and Melody - A Research Protocol - public.pdf>) | [14 pages](c_singability/pdf/neurips.pdf) | [Unexecuted protocol](c_singability/research/protocol.md) |
| D. Evidence-Localized and Calibrated Music Criticism | [7 pages](<d_grounded_critic/pdf/Evidence-Localized and Calibrated Music Criticism - A Research Protocol for Verifiable Feedback - public.pdf>) | [14 pages](d_grounded_critic/pdf/neurips.pdf) | [Unexecuted protocol](d_grounded_critic/research/protocol.md) |

Each paper has one shared scientific source. All four papers separate `source/`, `pdf/`, `research/`, and `build/`; see the directory guides for [A](a_structure/README.md), [B](b_intervention/README.md), [C](c_singability/README.md), and [D](d_grounded_critic/README.md). In each folder, `source/main.tex` produces the default public edition at `pdf/<paper title> - public.pdf`, and `source/neurips.tex` enables the checklist for `pdf/neurips.pdf`. Public PDFs retain all scientific content, references, technical appendices and limitations. Public filenames use the complete displayed title, joining subtitle lines with ` - `. The title page of each preprint edition follows the typography of the [APS author block](demo/APS.pdf). The name **Xuhua Zhang**<sup>1,2</sup> is followed by <sup>1</sup>Zhongguancun Academy, Beijing, China and <sup>2</sup>Zhongguancun Institute of Artificial Intelligence on separate lines. The fourth line gives [zhangxuhua@zgci.ac.cn](mailto:zhangxuhua@zgci.ac.cn). The NeurIPS-format edition appends the complete venue checklist. A double-blind submission requires an anonymized manuscript.

All four papers link to the public manuscripts and reproduction notes in the **Code availability** paragraph before the references. Research code and model checkpoints are access-controlled. [Harmony Forge public repository](https://github.com/alhambraGod/harmony-forge-public)

These are four research directions, not four completed NeurIPS-level contributions. [The research standard](RESEARCH_STANDARD.md) distinguishes presentation requirements from originality, technical correctness, significance, and adequate evidence, using verified published examples. [The citation audit](citation-audit.md) records the shared bibliography. Each NeurIPS-format edition includes an honestly answered venue checklist; unavailable evidence is not filled with invented results.

[Download public / arXiv PDFs and standalone LaTeX sources](../deliverables/harmony-forge-public-arxiv.zip) or [download NeurIPS-format PDFs and standalone LaTeX sources](../deliverables/harmony-forge-neurips-format.zip). Each bundle contains four papers, with a separate self-contained source folder per paper. The source folders are compiled independently and their rendered output checked against the delivered PDFs. These are review bundles, not a combined four-paper arXiv submission.

The earlier single bundle and pre-split files are preserved in the [edition archive](../archive/2026-11-04-before-two-editions/README.md). [The controlled-study report](../research/controlled-study-report.md) records A's complete results, including the stronger locality and shifted-grid controls.

## Build and inspect

Readers can compile any paper using the standalone LaTeX sources in the edition bundles. Extract the selected bundle, enter the paper's folder under `sources/`, and run the following commands with a full TeX distribution.

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

The following commands regenerate research outputs and build both editions in the access-controlled development checkout. Run them from its root with the pinned Python environment.

```bash
.venv/bin/python scripts/report_pilot.py
.venv/bin/python scripts/check_attention_identities.py
.venv/bin/python scripts/report_controlled_study.py
.venv/bin/python scripts/build_papers.py
.venv/bin/python scripts/package_paper_editions.py
```

The build and packaging commands use the locally installed Tectonic 0.15.0 binary and cached standard TeX resources. The build command accepts `--tectonic /path/to/tectonic` for another installation, or `--online` when missing standard resources must be downloaded. The packaging command also accepts `--tectonic /path/to/tectonic`. Use the repository builder for all four papers so auxiliary files go to `build/public/` and `build/neurips/` while final PDFs go to `pdf/`. Shared inputs remain in `papers/`; keep that layout when copying the workspace.

The official template provenance and archive hash are in [vendor/source.json](vendor/source.json). Each paper receives an identical, unmodified copy of the official style. The venue style sets the page geometry and body typography. The shared preamble formats the two affiliations and email and loads the mathematical, table, figure, citation, and link packages. Preprint mode is used instead of the accepted-paper `final` option.

[Build metadata](build-manifest.json) records source, dependency, and PDF hashes. [PDF review](pdf-review.md) records page counts, English-only checks, citations, and rendered-page inspection. The development checkout lists build and rendering dependencies in `requirements-pdf.txt`. Consult the [reproducibility guide](../docs/REPRODUCIBILITY.md) for details about the materials available in this repository.

## Research and publication boundaries

The original and follow-up experiments must remain separate: the latter was designed after observing the former. A new held-out work selection does not erase design adaptation, and confidence intervals are conditional on the fitted seeds. Counts, code tests, mathematical checks, and listening-quality evidence are different evidence types.

The three unexecuted directions require real datasets, implementations, matched baselines, ablations, and independent task-specific evaluation before results and conclusions can be completed. Shared components do not automatically justify separate publications. If the evidence supports only one contribution, the papers should be consolidated.

Contributions, funding, and conflicts still require confirmation by the responsible investigator. AI assistance is disclosed. The public repository distributes the manuscripts and accompanying reproduction materials. The papers have not been submitted to a conference or uploaded to arXiv.
