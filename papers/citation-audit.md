# Citation Audit

Audit date: 4 November 2026. This record preserves the 15 previously checked sources, using author arXiv records, official data releases, and the repository's verified source index. It is not a systematic or exhaustive literature review. Verification covers authors, titles, versions, and the tasks studied; it does not mean that this project has replicated the results or established the novelty of its proposals.

The shared [BibTeX file](references.bib) records explicit arXiv versions where verified. Its year fields refer to the cited version: for example, MusicGen was originally released and published at NeurIPS in 2023, while the cited arXiv v3 is from 2024. The key `copet2024musicgen` therefore identifies that version, not a NeurIPS 2024 paper. Unverified conference volume/page metadata are not invented. Slakh retains its verified arXiv identifier without an invented version suffix.

| BibTeX key | Primary source | Supported scope and limits |
|---|---|---|
| huang2018musictransformer | [1809.04281v3](https://arxiv.org/abs/1809.04281v3) | Prior work on relative attention for music; author/title identity checked. It does not establish novelty for this project's grouping bias. |
| yu2022museformer | [2210.10349v2](https://arxiv.org/abs/2210.10349v2) | Prior fine- and coarse-grained attention over music bars. The current two-second MIDI groups are not equivalent to verified score bars. |
| hawthorne2019maestro | [1810.12247v5](https://arxiv.org/abs/1810.12247v5) | MAESTRO and factorized symbolic/audio modeling. The specific v3 dataset used here is documented separately by its official metadata and local manifest. |
| yu2026midirepa | [2610.20967v1](https://arxiv.org/abs/2610.20967v1) | Symbolic representation supervision for flow-based audio generation. It must not be described as an accepted ICME 2026 paper. |
| hawley2026midiraejepa | [2607.14537v1](https://arxiv.org/abs/2607.14537v1) | Prior work on explicit equivariant and hierarchical representations. Existence of the paper does not validate this project's related hypotheses. |
| copet2024musicgen | [2306.05284v3](https://arxiv.org/abs/2306.05284v3) | Conditional generation with discrete audio tokens. Its experimental claims remain those of the cited authors. |
| rouard2025musicgenstem | [2501.01757v2](https://arxiv.org/abs/2501.01757v2) | Existing multi-stem generation and editing. Compound surnames such as San Roman are protected in BibTeX. |
| wu2026stemphonic | [2602.09891v1](https://arxiv.org/abs/2602.09891v1) | Flexible synchronized multi-stem generation; this capability is not an unexplored area. |
| manilow2019slakh | [1909.08494](https://arxiv.org/abs/1909.08494); [author-institution record](https://merl.com/publications/TR2019-124); [official data record](https://zenodo.org/records/4599666) | Candidate multi-track audio/MIDI data. It has not been downloaded or approved for a particular use by this project; release and licensing checks remain necessary. The surname Le Roux is protected in BibTeX. |
| lipman2023flowmatching | [2210.02747v2](https://arxiv.org/abs/2210.02747v2) | Foundational Flow Matching work, not an original principle introduced by this project. |
| ding2025songcomposer | [2402.17645v2](https://arxiv.org/abs/2402.17645v2) | Chinese/English lyric–melody tuple modeling; it must not be described as lacking Chinese support. |
| li2026aria | [2610.07902v1](https://arxiv.org/abs/2610.07902v1) | Audio-driven melody–tone relations for Cantonese lyric authoring. It is not a directly comparable Mandarin baseline unless language, inputs, and task are matched. |
| zhu2026muqeval | [2603.22677v2](https://arxiv.org/abs/2603.22677v2) | Per-sample music-quality prediction and its limitations. Version 2 lists Di Zhu, Zihan Chen, and Zixuan Li; the middle author is retained. |
| ghosh2025musicflamingo | [2511.10289v1](https://arxiv.org/abs/2511.10289v1) | Music understanding/reasoning, not an absolute ground truth for aesthetics or an audio-generation baseline. |
| kilgour2019fad | [1812.08466v4](https://arxiv.org/abs/1812.08466v4) | A distance between audio-feature distributions; it cannot substantiate a localized comment about an individual recording. |

The drafts use these works for concise positioning and method provenance. They do not transfer published experimental scores into this project's results. A defensible novelty claim still requires full-text comparisons, additional nearest-neighbor searches, and appropriate experiments. Citation-key consistency can be checked against the shared BibTeX file; PDF rendering and bibliography compilation are separate integration checks.

Additional official review criteria and verified NeurIPS examples are documented independently in [RESEARCH_STANDARD.md](RESEARCH_STANDARD.md). Their proceedings status is not inferred from arXiv year fields. The shared bibliography is unchanged by this audit translation.

## Additional method foundations in the NeurIPS-format revision

These three entries were verified against their primary proceedings records on 4 November 2026 and added to the shared bibliography. They identify established methods rather than claiming new performance results.

| Key | Primary source | Use and boundary |
|---|---|---|
| sarawagi2004semimarkov | [NeurIPS 2004](https://proceedings.neurips.cc/paper/2004/hash/eb06b9db06012a7a4179b8f3cb5384d3-Abstract.html) | Prior art for conditional segment models and dynamic-programming inference; C's finite-state design is not presented as inventing these tools. |
| guo2017calibration | [ICML 2017 / PMLR](https://proceedings.mlr.press/v70/guo17a.html) | Temperature scaling and calibration are established methodology; effectiveness for music remains untested here. |
| geifman2017selective | [NeurIPS 2017](https://proceedings.neurips.cc/paper_files/paper/2017/hash/4a8423d5e91fda00bb7e46540e2b0cf1-Abstract.html) | Risk–coverage and rejection are prior art; D does not inherit a distribution-free risk guarantee merely by using these metrics. |

The current shared bibliography therefore contains 18 entries. All citation keys and rendered references are checked during the final build.
