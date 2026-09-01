# Integration Pack Requirements

A pack submitted on a branch named `integration/<slug>` is publishable only when every
requirement below is met. The pack lives in the folder `integrations/<slug>/`.

## Required files

The folder must contain all three of:

- `manifest.json`
- `handler.py`
- `README.md`

## Manifest rules

`manifest.json` must be valid JSON containing non-empty string values for all of:

- `integration_id` — must equal the slug of the branch (the part after `integration/`)
- `version`
- `auth_type`
- `review_status`

## Review status

`review_status` must be exactly `approved`.

## Documentation rules

`README.md` must contain a level-2 Markdown heading whose line starts with `## Support`.

## Outcome

A pack that satisfies every rule is `Approved` with reason code `PASS`.

Otherwise it is `Rejected` with the first failing reason code in this order:

1. `MISSING_FILE` — one of the required files is absent.
2. `INVALID_MANIFEST` — `manifest.json` is not valid JSON, a required field is absent or
   empty, or `integration_id` does not equal the slug.
3. `NOT_APPROVED` — `review_status` is not `approved`.
4. `MISSING_SUPPORT_SECTION` — `README.md` lacks the `## Support` heading.
