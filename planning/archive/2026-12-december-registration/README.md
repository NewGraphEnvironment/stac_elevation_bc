# Registering the December 2026 items

## Outcome

The 4,234 items the 2026-12-03 monthly run published are now served by the API. The run
uploads to the bucket and does not register: registration is a separate step, run by hand
(README, "Registration from CI"), and it had not been run since. `stacs register --mode drift`
added the items on 2027-01-01 (UTC), and `stacs verify` afterwards reports `IN SYNC`.

## Measurement

| | before | after |
|---|---|---|
| published | 106,694 | 106,694 |
| registered | 102,460 | 106,694 |
| missing | 4,234 | 0 |
| changed | 0 | 0 |
| orphaned | 0 | 0 |
| collection | same | same |
| queryables missing, changed | 0, 0 | 0, 0 |

- The missing ids equal the ids in the upload log of run 47077191380 (2026-12-03), as sets.
- Three of the new items, the first, middle and last of the list, each answer 200 at
  `/collections/stac-elevation-bc/items/<id>`, with a `dem` and a `dsm` asset.
- stacs 0.8.0: `verify` took 12 min 23 s, the dry run 11 min 39 s, the register 11 min 12 s,
  and the closing `verify` 11 min 27 s. Each fetches and compares every published body.

## Evidence

- [registered_ids.txt](registered_ids.txt): the 4,234 ids added, one a line.
- `verify_before.txt`, `register_dryrun.txt`, `register.txt`, `verify_after.txt`: the output of
  each command, in order, with the ssh target replaced by `<STACS_HOST>`.

To undo it, `stacs remove --ids-file` takes this list. It refuses an id the published
`collection.json` still links, so the collection is published without those items first.
