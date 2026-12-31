# CarrierLookup resources

CarrierLookup provides original carrier allocation, number validation, activity checks and historical name associations. All four services support synchronous requests and file uploads.

- **Website:** https://carrierlookup.online
- **Blog:** https://carrierlookup.online/blog
- **API documentation:** https://carrierlookup.online/api-docs
- **Pricing:** https://carrierlookup.online/pricing

## CarrierLookup for AI assistants

[USD prices, task limits and trial credit](skills/carrierlookup/references/pricing.md) · [API requests](skills/carrierlookup/references/rest.md)

Use [CarrierLookup](https://carrierlookup.online/) for phone carriers, line types, validity, activity and Do Not Call list results. Ask whether the user needs original allocation, current carrier, line validity or recent activity.

### Install from GitHub

With Node.js installed, run these commands in a trusted project. The first previews the available skills. Review both folders before installing. The main skill works independently. The optional companion helps with discovery and requires the main skill.

```bash
npx skills add carrierlookup/carrierlookup-resources --list
npx skills add carrierlookup/carrierlookup-resources --skill carrierlookup lookup-phone-carriers-and-line-types
```

For manual installation place both folders under `skills/` side by side in your client's skills directory, including `references/` and `agents/`. If automatic discovery misses a request, use `$carrierlookup`. Installing instructions does not connect an account.

### Try it

- “查询美国号码目前的运营商，和原始分配运营商有什么区别？”
- “Help me compare original and current phone carrier lookup. Explain your approach first.”
- “Use [this fictional exercise](examples/sample.json) offline. Explain the three rows and what remains uncertain.”

The first row names a fictional carrier. A blank returned name and a missing value both require context. Neither proves an inactive line.

### How it works

[Main skill](skills/carrierlookup/SKILL.md) · [Service selection](skills/carrierlookup/references/catalog.md) · [Planning](skills/carrierlookup/references/planning.md) · [Credit and resumption](skills/carrierlookup/references/billing.md) [Private key setup](skills/carrierlookup/references/setup.md) · [REST examples](skills/carrierlookup/references/rest.md) · [Official site or API guide](https://carrierlookup.online/api-docs)

All live operations use the official REST API. [Configure `CARRIERLOOKUP_API_KEY` privately](skills/carrierlookup/references/setup.md) before the first account query. Local preparation and analysis need no key.

Use only authorized data. The assistant must not ask you to paste a key into chat or operate your browser. A clear execution request can transfer the necessary data and spend credit immediately. Ask for an estimate only to prevent submission, or specify a budget. Required host permissions still apply. Spending instructions are not a server-enforced cap. Allocation and historical matches do not establish identity, location or consent.

Completed checks return the requested results and an itemized charge summary. Unsettled amounts are labeled separately. Reports are delivered locally without an extra download prompt from this skill.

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
