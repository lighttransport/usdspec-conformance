# Local verification run — 2026-12-15

Complete local verification was run with the stock OpenUSD 26.11 oracle and the
source-built local OpenUSD track. Build products and execution records remain in
the ignored `build/` directory. The earlier 2026-11-07 setup report is retained at
[`verification-2026-11-07.md`](verification-2026-11-07.md).

## Environment and revisions

- Lean/Mathlib 4.35.0 via elan, with the local `.lake` cache.
- LightUSD source: `$LIGHTUSD_ROOT` (`main` branch), revision
  `1bcfb9ba1cba702b4f7625d6efe4413c20438674`, including the LEAN-813 layer
  statement-termination parser enforcement.
- Local OpenUSD source: `$OPENUSD_ROOT`, revision
  `372361a1db813e4ca957eedcd6e5209e11c122ed`, with existing user modifications;
  built as a core-only Release install at `build/openusd-local`.
- Stock baseline: `usd-core==26.11`, Python 3.11, isolated under
  `build/stock-openusd-oracle`.
- AOUSD supplemental release 1.0.1, checkout pin
  `c15ae0cad3ed9e07a25dffd6699627d2c166cab0`; Unicode UCD 15.1.0 hash-pinned.

## 2026-12-15 run notes

- The upstream `aousd/specifications-public#3` correction is represented as
  `LEAN-813` (status: resolved in next AOUSD spec) and covered by the generated
  USDA acceptance vectors. LightUSD strict parsing and both OpenUSD 26.11 tracks
  agree on the revised layer statement-separation cases.
- The domain composed-validation vector expectation for the MaterialX node-def
  output-type mismatch was refreshed to LightUSD `main`'s current
  `shade.materialX.outputType` rule, and the canonical vector copy in LightUSD
  was refreshed (`native_vector_copy` passes).
- Local `lightusd-c` generated lowerings were regenerated with
  `python3 tools/lean2c.py` so `lean2c_check`, `c2lean_check`, and `cdiff` could
  run instead of skipping.
- `domain_mtlx_runtime` is skipped because the available stock and local OpenUSD
  builds do not include `usdMtlx`. It exits with the harness skip status (77);
  no MaterialX-enabled OpenUSD installation was available for this run.

## Final measurements

CTest registered **49 tests**: **48 passed, 1 skipped, 0 failed**, in 659.77
seconds (excluding builds). The skipped test is the optional MaterialX runtime
comparison above. Stock and local OpenUSD oracle tracks both completed without
skips outside that optional MaterialX case.

| Check | Measured result |
|---|---|
| Lean build and proofs | Full `UsdSpec` build passed; `usdspec-test` passed |
| Axiom audit | 3,842 theorems (588 private helpers) across 59 modules; only `propext`, `Classical.choice`, `Quot.sound` |
| Generated artifacts | 33 artifacts have no drift from Lean generators; native committed copies agree |
| Native vector replay | 39,101 assertions, zero failures; native validation suite passed |
| USDA acceptance | LEAN-813 layer separator and root-ordering cases pass in Lean, strict LightUSD `main`, and stock/local OpenUSD 26.11 |
| Domain composed validation | 194 authored/composed/USDC-reopened probes pass, including MaterialX output-type diagnostics |
| Reflection | All 61 Lean references resolve; reflection table, compiled environment, and checker tests pass |
| Unicode | Hash-pinned UCD 15.1.0 conformance, table invariants, negative controls, and idempotence sweep pass |
| Composition conformance | Stock and local strict lossless PCP comparisons pass at the configured 15-difference ceiling; supplemental categories pass |
| Harness/provenance | Oracle runtime/failure controls pass; stock and local provenance records refreshed |

Execution records: `build/ctest-2026-12-15-final.log`, `build/results.xml`,
`build/stock-provenance.json`, and `build/local-provenance.json`.

The strict lossless PCP ceiling remains 15; this report does not claim PCP parity.
No external implementation sources were changed for this verification run.
