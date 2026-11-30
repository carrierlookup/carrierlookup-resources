# CarrierLookup resources

Official technical resources, guides and developer articles for **CarrierLookup** — original carrier, line type, phone validation, activity and phone-to-name lookups.

- **Website:** https://carrierlookup.online
- **Blog:** https://carrierlookup.online/blog
- **API documentation:** https://carrierlookup.online/api-docs
- **Pricing:** https://carrierlookup.online/pricing

## What is in this repository

This repository is the public home for CarrierLookup technical writing that is published outside the website:

- **[Issues](../../issues)** — short technical notes on integration, result interpretation and operational practice.
- **[Discussions](../../discussions)** — longer announcements and product guidance under the *Announcements* category.

The canonical version of every product fact lives on the website. Where an article and the site disagree, the site wins.

## Official API example repositories

Each repository has an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Product | Shape | Repository |
|---|---|---|
| [Original Carrier Lookup](https://github.com/carrierlookup/phone-carrier-lookup-api) | Realtime | `phone-carrier-lookup-api` |
| [Global carrier lookup](https://github.com/carrierlookup/bulk-carrier-lookup-api) | Bulk (async) | `bulk-carrier-lookup-api` |
| [Instant Phone Validation](https://github.com/carrierlookup/phone-number-validation-api) | Realtime + Bulk (async) | `phone-number-validation-api` |
| [Instant Number Activity Check](https://github.com/carrierlookup/number-activity-checker-api) | Realtime + Bulk (async) | `number-activity-checker-api` |
| [Phone to Name](https://github.com/carrierlookup/phone-to-name-api) | Bulk (async) | `phone-to-name-api` |

A **realtime** check answers inside the same HTTP response (`POST /api/v1/check`, or `POST /api/v1/batch-check` for several identifiers). A **bulk task** takes a file and answers later (`POST /api/v1/bulk-tasks`). Base URL `https://api.carrierlookup.online`.

## Responsible use

CarrierLookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by CarrierLookup. Questions and integration problems: https://carrierlookup.online/contact*
