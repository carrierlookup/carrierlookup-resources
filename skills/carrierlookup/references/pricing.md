# CarrierLookup prices and limits

[Official prices](https://carrierlookup.online/pricing) · [API documentation](https://carrierlookup.online/api-docs) · [Funding and resumption](billing.md)

Use the public rates for requested estimates and internal planning. Prices are static and account terms may differ. Distinguish known upload restrictions from billing floors. For an explicit cap or price condition, verify that the entire requested operation fits, including any minimums. If unable to establish that, pause and explain once. For an uncapped, explicit execution request proceed at the configured account rate without requiring a quote, screenshot, currency conversion or separate payment confirmation. Never run a paid price probe.

## Rates and minimums

| API service | Mode | USD per unit | Minimum billable units per file |
| --- | --- | ---: | ---: |
| `carrier` | Realtime | 0.001 | — |
| `number_validation` | Realtime | 0.004 | — |
| `number_activity` | Realtime | 0.008 | — |
| `phone_to_name` | Realtime | 0.004 | — |
| `carrier_batch` | File | 0.001 | 500 |
| `number_validation_batch` | File | 0.002 | 500 |
| `number_activity_batch` | File | 0.004 | 500 |
| `phone_to_name_batch` | File | 0.004 | 0 |
| `us_carrier_premium_batch` | File | 0.0025 | 1100 |
| `dnc_batch` | File | 0.0018 | 500 |

For a positive number of billable results, apply the floor to each file separately. Zero billable results cost zero under the published file rules. For an upper bound assume every eligible row is billable. A file floor is not a minimum upload count. Do not count refunds until posted. Realtime checks have no file floor. Compare the cost of equivalent outputs only.

Reverse lookup charges only for names found. Current-carrier bulk is for US/Canada. A billable 100-number current-carrier task costs $2.75 at its floor. DNC covers US, India and Vietnam. Check coverage first.

The basic permanent top-up displayed is $19.90. Confirm local checkout terms, promotions and recurring-plan expiry before recommending a purchase. Do not confuse this package price with a minimum task cost.

## Trial

Request $0.10 in trial credit, equivalent to 100 original-carrier checks at list price. The user signs up and contacts official support personally. Verify eligibility, expiry and applicable products before deducting any trial credit. An offer is not an available balance.
