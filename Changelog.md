This page summarises what changed in each NosoGraph release, newest first. It is
the wiki-side companion to the machine-readable [`CHANGELOG.md`](https://github.com/STTLab/NosoGraph/blob/main/CHANGELOG.md)
in the repository — see that file (and the linked GitHub releases) for the full,
per-commit detail.

> **Prerelease suffixes:** `-demo.N` marks a demo build (mainline + `example/demo-kit/`,
> cut from a release branch); `-rc.N` marks a release candidate on the mainline.

## Version summary

| Version | Date | Kind | Summary of changes |
|---|---|---|---|
| [`0.3.0-rc.1`](https://github.com/STTLab/NosoGraph/blob/main/CHANGELOG.md#030-rc1---2026-08-15) | 2026-08-15 | RC (minor) | **Breaking CLI rename:** `--pipeline metagenomics` → `--pipeline kraken2-classify`, aligning the selector with the vendored `KRAKEN2_CLASSIFY` module. Behaviour, outputs, and KG schema unchanged. |
| [`0.2.1-demo.1`](https://github.com/STTLab/NosoGraph/releases/tag/v0.2.1-demo.1) | 2026-07-14 | Demo (patch) | Vendored-module refresh + `main.nf` call-site fix (`BACTERIAL_ASSEMBLY` gained a 4th input, `pilon_iter`). **Long-read-only assembly is now first-class:** Pilon is skipped when no short reads are supplied and CheckM2 always runs. |
| [`0.2.0-demo.1`](https://github.com/STTLab/NosoGraph/releases/tag/v0.2.0-demo.1) | 2026-07-09 | Demo (minor) | Default engine switched **conda → containers** (singularity); KG exporters run on host Python with typed-DSL I/O; minimum **Nextflow ≥ 26.04.4**; vendor-bump CI workflow added; demo-kit lives on the release branch only. |
| [`0.1.1-demo.1`](https://github.com/STTLab/NosoGraph/releases/tag/v0.1.1-demo.1) | 2026-07-03 | Demo (patch) | Metagenomics classification switched to the vendored single-step `kraken2-classify` module; removed the `epi2me-labs/wf-metagenomics` submodule (which had locked the project to Java 17–20 / Nextflow v24). |
| [`0.1.0-demo.1`](https://github.com/STTLab/NosoGraph/releases/tag/v0.1.0-demo.1) | 2026-07-02 | Demo (initial) | Initial demo prerelease. |

## Notes on versioning

- NosoGraph follows [Semantic Versioning](https://semver.org/). On the `0.x`
  line, a change that breaks the default invocation or the CLI is a **minor**
  bump (e.g. the container-default switch in 0.2.0 and the `--pipeline` rename
  in 0.3.0).
- The demo release lives on a `vMAJOR.MINOR.x-demo.N` **release branch** (mainline
  plus `example/demo-kit/`); `main` stays a clean mainline with no demo-kit.
- Tags are `vMAJOR.MINOR.PATCH[-suffix.N]` and are GPG-signed.
