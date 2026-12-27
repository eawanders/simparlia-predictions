# Simparlia prediction hashes

**`ledger.jsonl` holds hashes only, not predictions.** You cannot read a prediction here, and a hash
does not show what a prediction says. We do not publish the predictions.

We forecast votes in the House of Commons. Each forecast is saved before its vote. Each day, before
a vote can be held, we publish a fingerprint (a salted SHA-256 hash) of each new forecast. This lets
an auditor whom we choose check that a forecast was made before the vote and has not changed.

Anyone can check that the ledger itself has not changed. A day with no forecast still has a line.

## The files

- `ledger.jsonl`: one line a day. `date`; `previous`, the root of the line before (64 zeros on the
  first line); `hashes`, one for each forecast, sorted; `root`, the hash of the whole line.
- `stamps/<date>-<first 12 characters of the root>.tsr`: a signed time for that root, from an
  outside timestamp service (RFC 3161). We cannot choose the time in it.

## Check a forecast (auditors only)

We give the auditor, in private, a file of two lines: a secret salt, then the forecast.

1. Hash the file: `shasum -a 256 forecast.txt`
2. Find that hash in `ledger.jsonl`. The `date` of its line is the day it was public.

## Check a day (anyone)

1. Work out the root from the date, the previous root and the hashes. It must equal `root`:

   ```sh
   grep '"date":"2027-01-05"' ledger.jsonl | jq -r '.date, .previous, .hashes[]' | shasum -a 256
   ```

2. Check the signed time. `CERTIFICATES` is your computer's list of trusted certificates, for
   example `/etc/ssl/cert.pem` on a Mac or `/etc/ssl/certs/ca-certificates.crt` on Debian:

   ```sh
   openssl ts -verify -digest ROOT -in stamps/FILE.tsr -CAfile CERTIFICATES
   openssl ts -reply -in stamps/FILE.tsr -text | grep 'Time stamp'
   ```

3. Check that `previous` equals the `root` of the line before. If a line is changed or removed,
   every line after it stops matching.
