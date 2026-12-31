# cache-key-audit

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check cache-key-audit`. This repository is archived.

Find tenant and user isolation risks in cache key designs.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-tenant` | high | Tenant dimension is missing | Include tenant or workspace ID in the cache key |
| `missing-user` | medium | User dimension may be missing | Include user ID for personalized responses |
| `shared-cache` | low | Shared cache is enabled | Confirm response is safe for shared caching |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/cache-key-audit.git
cd cache-key-audit
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
cache key /account/settings tenant missing user missing shared true
```

```bash
cache-key-audit examples/sample.txt
```

```text
# cache-key-audit report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `missing-tenant` in `line:1`: tenant dimension is missing
  - next: Include tenant or workspace ID in the cache key.
- **medium** `missing-user` in `line:1`: user dimension may be missing
  - next: Include user ID for personalized responses.
- **low** `shared-cache` in `line:1`: shared cache is enabled
  - next: Confirm response is safe for shared caching.
```

A record that passes every check looks like this:

```text
cache key tenant:{tenant_id}:user:{user_id}:settings shared false ttl 300
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/cache_key_audit/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
