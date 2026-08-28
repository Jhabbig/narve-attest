# narve-attest

Daily seal manifest for [narve](https://github.com/Jhabbig)'s prediction
audit log. The log itself is private — it is the product — but its hashes
are public, so any disclosed slice of it can be verified cold.

## How the record works

- narve writes every stated forecast (and every graded outcome) to an
  append-only log at generation time: one canonical JSON line per record,
  one file per UTC day.
- Shortly after each UTC midnight, a seal job validates each completed
  day file and appends one line to `manifest.jsonl` here: the file's
  sha256 over its exact bytes, its record count, and its written-at span.
- The **push timestamp of the commit that first published a day's hash**
  is the anchor: every record in that file verifiably existed no later
  than that moment.

## Manifest format

One JSON object per line:

```json
{"day": "2026-08-28", "file": "log/2026-08-28.jsonl", "sha256": "…",
 "n_records": 44, "first_written_at": "…", "last_written_at": "…",
 "sealed_at": "…", "schema": 1}
```

## Verifying a disclosed day file

```
shasum -a 256 log/2026-08-28.jsonl
```

Compare against the `sha256` for that day in `manifest.jsonl`, and the
publication time against this repo's commit history (`git log -p
manifest.jsonl`, or the commit dates shown by GitHub).

## The claim, precisely

This proves: the disclosed bytes existed **before** the commit that
published their hash, and no sealed byte changed afterwards. Timestamps
*inside* records are attested by the operator and bounded by the seal;
the gap between a record's `written_at` and its day's `sealed_at` is the
anchor lag, visible per record. Hashes prove existence, never
completeness — coverage and methodology are documented in the trial
export that accompanies any disclosed data.
