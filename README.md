# dailyquote

Daily quote about AI for [klueter.net](https://klueter.net).

## Files

- `latest.json` – today's candidate, read by `approve.php` on klueter.net
- `quotes/YYYY-MM-DD.json` – archive, one file per quote date (the day the statement was made)

## Format

| Field          | Meaning                                                                 |
|----------------|-------------------------------------------------------------------------|
| `id`           | Unique ID, normally the quote date (`YYYY-MM-DD`)                        |
| `date`         | Date the statement was made or first published                           |
| `quote`        | Verbatim quote, at most 15 words; `…` marks an excerpt                   |
| `attribution`  | One sentence: who, where, when, context (no trailing period)             |
| `source_url`   | Primary source (https)                                                   |
| `context_url`  | Same source with a text fragment that highlights the full statement      |
| `verification` | `primary` (checked against primary source) or `secondary`                |
| `auto_publish` | `true`: published automatically; `false`: waits for manual approval      |
| `note`         | Optional note for the approval page                                      |
| `generated_at` | Time of the run (ISO 8601)                                               |

Quotes with `auto_publish: true` are published on klueter.net automatically; all others only after manual approval.
