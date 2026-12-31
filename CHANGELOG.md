# Changelog

## Unreleased

### Fixed

- Reject test result imports whose saved job configuration cannot verify the step, and preserve incomplete reports across reimports (#132).

## 0.1.2 (2026-12-29)

### Fixed

- Reject conflicting `--json` and `--format` options before credential lookup or network access (#26, #30).
- Distinguish complete exact-limit chunked logs from truncated downloads (#28, #32) and fall back to a single failed-step log on chunked overflow while enforcing the combined log byte budget and keeping the capped job log on step errors (#57, #68).
- Report failed workflow attempts independently of each run's latest conclusion with `summary.failed_attempt_count` (#29, #33), fix singular/plural count grammar (#12, #19), and distinguish `action_required` approval gates from failed checks (#70).
- Show `failed step only` log scope in terminal and Markdown reports (#25, #52), omit dangling terminal `source` labels for invalid job URLs (#42, #44), and separate bullet lists from following log counts and next steps (#39, #50).
- Avoid assertion and source-frame advice for test failures without a trace or assertion (#40, #51), prefer explicit test exceptions over displayed assertion snippets (#70), and keep classified evidence scoped to its runner step (#65).
- Normalize diagnostic paths (including Windows drive letters and `line,col` locations) without stripping numeric arguments from dotted calls (#67).
- Align matching-baseline attribution reasons with their verdict (#58, #61), require matching local reusable workflow trees (up to 10 files / 128 KiB each) during baseline comparison (#66), clarify anonymous HTTP 401 error wording (#41, #48), and reject invalid `run_attempt` metadata during collection (#38, #45).

### Performance

- Reduce peak memory during multi-job report construction by reusing private report lists and fast-pathing printable strings in `clean_text()` (#15, #35).

### Packaging and maintenance

- Add `pyyaml` runtime dependency (and `types-pyyaml` dev dependency) for bounded local reusable workflow parsing (#66).
- Automate safe `pull_request_target` Gemini advisory reviews on `main` (#34), document fork PR CI approval policy (#49), refresh README and post-release audit docs (#31, #60), and share the offline synthetic report fixture between tests and benchmarks (#16, #43).

## 0.1.1 (2026-12-28)

- Replace the checkout evidence regex with a linear parser for Git fetch options. Exact refspec and merge-parent verification are preserved.
- Clarify the next step for possible flaky failures and document collecting a single workflow attempt.
- Add cross-platform CI, CodeQL, dependency review, advisory Scorecard, and an optional maintainer-triggered Gemini review.

- Improve pytest diagnostics, same-run grouping, workflow-only outcomes, and baseline discovery.
- Retrieve oversized logs by failed step when available and retain partial evidence on transient errors.
- Add the `--version` flag alongside the existing version command.

## 0.1.0

First public beta.

- Added terminal, Markdown, and JSON diagnostic reports with coverage and next steps.
- Added centralized secret redaction, control-sequence sanitization, and stricter GitHub request and download limits.

- Attribute supported failure groups using comparable CI evidence at the exact base revision.

- Group exact, supported failure fingerprints within one PR revision and preserve job and workflow evidence for every occurrence.

- Added deterministic per-job log classification, extracted failure evidence, and normalized fingerprints to ingestion.

- Added read-only GitHub Actions ingestion from PR and workflow run URLs, including attempt and job metadata and bounded failed-job logs.
- Added installable CLI with help and version commands.
- Added local development checks, GitHub Actions CI, and project documentation.
