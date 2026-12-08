# Public reproduction and access guide

## Build a manuscript

Download the selected edition from the [release index](../deliverables/README.md) and extract it. Each source folder is self-contained. With a full TeX distribution available, run the following commands in the chosen `sources/<paper>/` directory.

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

The original PDF can be compared with the copy delivered in the same ZIP. Published bundle digests and the rendering checks for this release are in the [distribution manifest](../deliverables/manifest.json). Readers can check a downloaded ZIP using `shasum -a 256 <filename>` or `sha256sum <filename>`.

## Verify the published evidence

- Paper A's [frozen protocol](../research/controlled-study-protocol.md) and [configuration](../configs/controlled_study.json) have their original SHA-256 digests in the [design record](../research/controlled-study-design-freeze.json).
- The [controlled study](../results/controlled/temporal_controls_20261104/summary.json) and [pilot](../results/pilot/maestro_pilot_20261104/summary.json) summaries give the recorded metrics. The [count-baseline summary](../results/diagnostics/count_baselines_20261104/summary.json) uses a repository-relative source-run path. This replaces the author machine's absolute checkout prefix in one JSON field. All numerical values are unchanged. The historical evidence record quotes the original file digest `e4803f1e5ac04966a78fc90e4da86d4b460cdb54836c0f2dd59592d76492732a`. The public copy hashes to `43e25e145fd3329c015acd3d20b54cfebacbc2d0c62b6de6db72ab9642ee90f3`.
- The papers report results for 32 normalized work IDs. A [subsequent analysis](../research/controlled-study-report.md) gives the interpretation after correcting known work overlaps.

## Research materials

The manuscripts link to the [public collection](https://github.com/alhambraGod/harmony-forge-public). The [PDF review](../papers/pdf-review.md) records the updated link checks, and the distribution manifest identifies the downloadable editions by their SHA-256 digests. Training and verification scripts, raw per-track records, acquisition manifests, binary datasets, checkpoints, and complete pre-revision archives are part of the separately maintained, access-controlled research repository. Historical command examples in the frozen papers assume access to that environment. The two downloadable publication bundles support the independent build above. For restricted research-material inquiries, use the correspondence address printed on each manuscript.
