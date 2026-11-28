# Changelog

Dates are the date the dataset was retrieved, not the date the policy changed.

## 2026.11.28

- **Correction:** `policy.valid_until` was 2026-12-31 applied as a blanket date to all
  50 countries. That is wrong for two of them.
- Added `policy.valid_until_applies_to` ("48 of the 50 listed countries") and
  `policy.validity_exceptions`: Brunei has no expiry date, Russia is valid until
  2027-12-31.
- Added `source.validity_faq` pointing to the official Embassy FAQ published
  2026-08-21 that states the three-way split. The country-list source URL is
  unchanged and still separate: the list and the expiry dates have different
  update cycles.
- Updated `warning` to require reading the exceptions alongside `valid_until`.
- Country list unchanged (still 50: Europe 35, Oceania 2, Asia 7, Americas 6).
- Consumers of `valid_until` alone should re-read it. This is a breaking semantic
  change for anyone treating that field as applying to every country.

## 2026.11.06

- Initial release.
- Source: National Immigration Administration, list published 2026-02-17.
- 50 countries: Europe 35, Oceania 2, Asia 7, Americas 6.
- `valid_until`: 2026-12-31 (later found to be an oversimplification — see above).
