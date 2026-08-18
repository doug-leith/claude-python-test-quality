# claude-python-test-quality

Reproducibility archive for **"The Quality of Claude AI-authored Python Tests Is Not
Weaker Than Human-authored Tests"** (D.J. Leith, Trinity College Dublin).
Paper: [arXiv:2608.15188](https://arxiv.org/abs/2608.15188).

## Summary

We evaluate the quality of Claude AI-written Python tests against human-written Python
tests from established open-source projects (Django, Pandas, and several others).
Hundreds of tests per corpus are scored under one identical protocol. Using one-sided
non-inferiority bounds, we find that tests written by recent Claude models (Sonnet/Opus
4.6 and later) are no weaker than the human-written corpora.

Distinguishing features of this study:

- The AI-written corpora are tests from real tools, not synthetic tests generated in
  isolation against a fixed target — the setup used by most other AI-test-generation
  studies.
- Every test is individually scored under three independent fault-injection protocols
  plus a seven-axis qualitative design rubric, allowing the methods to cross-validate
  each other.
- Tests are scored individually rather than at suite level, identifying exactly which
  specific tests need attention.

## What's in this repository

`report_on_test_quality_archive.zip` is a self-contained data-and-code archive: the
analysis scripts, the underlying data/results needed to regenerate every table and
figure in the report, and the drivers needed to re-run the mutation-testing studies
from scratch against fresh checkouts of each corpus.

## Getting started

```bash
unzip report_on_test_quality_archive.zip
cd report_on_test_quality
cat ARCHIVE_README.md
```

`ARCHIVE_README.md` documents the full layout, platform requirements, external
dependencies, and exactly which script reproduces which table or figure.
