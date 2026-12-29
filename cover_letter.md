# Cover letter: EcoCompute MLCube (JOSS submission)

29 December 2026

To the Editors,
Journal of Open Source Software

Dear Editors,

We are pleased to submit our manuscript *EcoCompute MLCube: a reproducible
energy-measurement container for quantized LLM inference* by Hongping Zhang,
Bo Chen, and Amarjith Sah for consideration as a JOSS software paper. The
software is developed in the public repository
[hongping-zh/ecocompute-mlcube](https://github.com/hongping-zh/ecocompute-mlcube)
and archived as `v1.0.0` (DOI
[10.5281/zenodo.25402564](https://doi.org/10.5281/zenodo.25402564); concept DOI
[10.5281/zenodo.23974825](https://doi.org/10.5281/zenodo.23974825)).

## Public development history

The `ecocompute-mlcube` repository became public on 13 July 2026 and reaches
six months of public development history on 13 January 2027; we plan to
submit after that date. It continues an earlier public line of work:
`ecocompute-ai` has been public since 13 January 2026 and `quant-energy`
since 26 June 2026. If the editors consider those predecessor repositories
relevant, they extend the continuous public development record beyond six
months today. We are glad to leave that judgment to the editors.

## Open development evidence

- **Releases and tags.** 23 public releases/tags published between 2026-09-26
  and 2026-12-19, including the archival `v1.0.0` release (same runtime as
  tag `schema-1.4-r14`), versioned schema and protocol releases, and
  version-pinned container image digests.
- **Tests and CI.** 366 CPU-only automated tests, run together with linters
  and release-pin checks in GitHub Actions, plus a GPU-less MLCube contract
  check.
- **Public issues and pull requests.** 18 public issues and 38 merged pull
  requests. Replication and diagnosis threads include the first community
  replication ([#15](https://github.com/hongping-zh/ecocompute-mlcube/issues/15),
  `@gkgo`, RTX 3050 Ti Laptop, TinyLlama-1.1B NF4), three Tesla V100S
  observations
  ([#42](https://github.com/hongping-zh/ecocompute-mlcube/issues/42),
  [#43](https://github.com/hongping-zh/ecocompute-mlcube/issues/43),
  [#44](https://github.com/hongping-zh/ecocompute-mlcube/issues/44),
  `@OliverYanghoo`), the A800 decode-only replication
  ([#52](https://github.com/hongping-zh/ecocompute-mlcube/issues/52),
  `@bochencs`, now co-author Bo Chen), and an independent H200 SmolLM3-3B NF4
  replication
  ([#67](https://github.com/hongping-zh/ecocompute-mlcube/issues/67),
  `@utjiachenli2001`, reported as `protocol-conformant` and
  `dataset-eligible`). Public verification and contribution threads also
  include the free-Colab T4 end-to-end verification
  ([#50](https://github.com/hongping-zh/ecocompute-mlcube/issues/50), by
  co-author Amarjith Sah) and pull requests
  [#20](https://github.com/hongping-zh/ecocompute-mlcube/pull/20),
  [#21](https://github.com/hongping-zh/ecocompute-mlcube/pull/21),
  [#22](https://github.com/hongping-zh/ecocompute-mlcube/pull/22),
  [#23](https://github.com/hongping-zh/ecocompute-mlcube/pull/23), and
  [#31](https://github.com/hongping-zh/ecocompute-mlcube/pull/31).
- **Issue-driven improvements.** Public replication reports changed the
  software: issue #52 led to the validator's §4.7.7 two-arm fix and to NVML
  active-device selection (commit `614676c`), and the V100S card-name report
  in #42–#44 led to the `gpu_arch auto` fix.

The manuscript includes author contributions, an AI-usage disclosure, and a
statement of competing interests.

Thank you for your consideration.

Sincerely,

Hongping Zhang (corresponding author), on behalf of all authors
