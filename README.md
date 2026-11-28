# China unilateral visa-free entry — machine-readable list

A small, versioned JSON mirror of China's **unilateral visa-free entry** policy, taken from
the National Immigration Administration. It exists so travel apps, spreadsheets and AI
assistants can consume the list without scraping a government page that is only published
in HTML.

**Read the validity date before using this.** The policy is time-limited and has already
been extended several times.

```json
{
  "policy": {
    "valid_until": "2026-12-31",
    "valid_until_applies_to": "48 of the 50 listed countries",
    "validity_exceptions": [
      { "country": "Brunei", "valid_until": null },
      { "country": "Russia", "valid_until": "2027-12-31" }
    ],
    "stay_limit_days": 30
  },
  "counts": { "total": 50 }
}
```

**Do not read `valid_until` as a blanket date.** It applies to 48 of the 50 countries.
Brunei has no expiry date and Russia runs until 31 December 2027. Consumers should read
`validity_exceptions` alongside `valid_until`. This distinction is easy to miss and several
travel guides get it wrong.

## What the policy actually says

Nationals of the 50 listed countries holding an **ordinary passport** may enter mainland
China without a visa for **business, tourism, visiting relatives or friends, exchange
visits, or transit**, for stays of up to **30 days**.

- No application and no fee.
- The stay is counted from **00:00 on the day after entry**, not from the moment you clear
  immigration.
- Applies to mainland China. Hong Kong and Macau are separate immigration areas with their
  own rules.

## Why 50 and not 45

Several official pages, including some embassy notices, still quote an older 45-country
version of this list. The 50-country list here is the one published by the NIA on
**17 February 2026**, which is the most recent. If you are comparing sources and the counts
disagree, check the date on each page before trusting either.

## Files

| File | Contents |
|---|---|
| `visa-free.json` | Countries grouped by region, policy conditions, source URL, validity date |

## Update procedure

1. Open the `source.url` in the dataset and `source.validity_faq.url` (the two can change
   independently — the country list and the expiry dates have different update cycles).
2. If the list, the validity dates, or the exceptions changed, update `visa-free.json` and
   bump `version`.
3. Add an entry to `CHANGELOG.md` with both the old and new validity dates.
4. Do **not** edit the country names to match a shorter style; they must match the official
   naming so the data can be diffed against the source.

## Status and honest limitations

- This is a **mirror, not the authority**. Always verify at the source before relying on it.
- The list changes when China signs or extends agreements, which has happened repeatedly.
  Treat a dataset with a past `valid_until` as unreliable rather than as "still roughly right".
- It covers the **unilateral** visa-free policy only. It does not cover the separate
  240-hour transit exemption, mutual visa-exemption treaties, or visa-free entry for Hong
  Kong and Macau.

## Licence

Data extracted from Chinese government publications. Offered under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it, including commercially,
with attribution to the National Immigration Administration as the source and a link back to
this dataset.

Maintained alongside [China Travel Checklist](https://chinatravel.pipiboy.com/).
