# CarrierLookup resources

CarrierLookup provides original carrier allocation, number validation, activity checks and historical name associations. All four services support synchronous requests and file uploads.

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

| Service | Single or list (1–100) | File (1–500,000) | Minimum billable entries per file |
| --- | --- | --- | ---: |
| Original carrier | [`carrier`](https://github.com/carrierlookup/phone-carrier-lookup-api) | [`carrier_batch`](https://github.com/carrierlookup/bulk-carrier-lookup-api) | 1,000 |
| Number validation | [`number_validation`](https://github.com/carrierlookup/phone-number-validation-api) | [`number_validation_batch`](https://github.com/carrierlookup/phone-number-validation-api) | 500 |
| Number activity | [`number_activity`](https://github.com/carrierlookup/number-activity-checker-api) | [`number_activity_batch`](https://github.com/carrierlookup/number-activity-checker-api) | 500 |
| Phone to name | [`phone_to_name`](https://github.com/carrierlookup/phone-to-name-api) | [`phone_to_name_batch`](https://github.com/carrierlookup/phone-to-name-api) | 0 |

## Choosing a request

Use `https://api.carrierlookup.online` with the `X-API-Key` header and numbers you are authorized to process.

- Use `POST /api/v1/check` for one E.164 number or `POST /api/v1/batch-check` for an ordered list. A list item with `exists: false` has no determined result.
- Submit one country per file to `POST /api/v1/bulk-tasks`. Send `country` before `file` and include the country code in each number. The default size limit is 20 MB.
- Poll `GET /api/v1/bulk-tasks/{id}` at intervals of at least 30 seconds. Download `data.result_url` when `data.status` is `success`. Billing minimums apply only to tasks with billable results.

## Interpreting results

The original carrier can differ from the current network after porting. Region and city refer to the allocation. Validation and activity both use `activated`, so keep the product code alongside the value. A phone-to-name match is historical and cannot verify ownership. Only matches are billed for that service.

## Responsible use

CarrierLookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by CarrierLookup. Questions and integration problems: https://carrierlookup.online/contact*
