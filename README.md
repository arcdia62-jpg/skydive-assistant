# Skydive Assistant

A local-first macOS assistant that responds primarily with on-screen annotations (boxes, arrows, labels) instead of speech.

## Design principles

- Annotation first: silent overlay guidance by default; speech optional.
- Safety-gated actions: clicks previewed with annotation and need explicit confirmation; high-risk actions (payments, transfers, deletions) refused.
- Assessor stop: result checked after each action; on mismatch or unknown state, stop instead of blind retry.
- Append-only audit log: hash-chained JSONL, read-only replay.
- Local first: sensitive data on-device by default; cloud only with explicit revocable consent.

## Status

Early development. Annotation overlay and safety layer implemented and unit-tested; macOS real-device acceptance in progress.

## License

MIT
