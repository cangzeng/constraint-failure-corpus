# ANCHORING.md — citation format for constraint-failure-corpus

This repository is citation material for `cangzeng/agent-math-ledger`. A register row
cites INTO this corpus; this corpus never points back. Status always lives in the
register (VERIFIED / FALSIFIED / SUSPENDED — specifically NOT failed).

## Citation shape

```text
constraint-failure-corpus/attachments/<volume file>@<40-hex-commit-sha>:"<quote-prefix>"
```

The PDF is the authoritative source. Any extracted text is for localization only.
`MANIFEST.txt` carries the sha256 of all seven PDF attachments; recompute before relying
on a quote.

## Cross-volume anchors

Anchors that cross volumes MUST carry the volume letter in the locator, e.g.:

```text
D:Open-Problem-2
G:Theorem-5.1
```

A bare locator without a volume letter is ambiguous across this series and is rejected
as an anchor.

## Discipline

- Readings are registered, never promoted.
- "not detected" is never written as "nonexistent".
- External Zenodo DOIs (general program: 10.5281/zenodo.24210701; per-volume DOIs in
  each volume's reference list) are external anchors, not claim certificates.
