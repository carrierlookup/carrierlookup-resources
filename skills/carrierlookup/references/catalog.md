# Service selection

Choose by input and requested output. This is a fixed reference. Verify availability, access and billable units before live use. Do not substitute a product or provider if an option is missing.

| Service | Code or website label | Input | Mode | Selected fields or purpose |
| --- | --- | --- | --- | --- |
| Original Carrier Lookup | `carrier` | phone | Realtime | carrier, underlying_carrier, number_type, country_code, region, city |
| Bulk Original Carrier Lookup | `carrier_batch` | phone_file | File | identifier, carrier, underlying_carrier, number_type, country_code, region, city |
| Bulk Phone Number Validation | `number_validation_batch` | phone_file | File | identifier, activated |
| Bulk Phone Number Activity Check | `number_activity_batch` | phone_file | File | identifier, activated |
| Reverse Phone Lookup | `phone_to_name` | phone | Realtime | name |
| Bulk Reverse Phone Lookup | `phone_to_name_batch` | phone_file | File | identifier, name |
| Phone Number Validation | `number_validation` | phone | Realtime | activated |
| Active Phone Number Checker | `number_activity` | phone | Realtime | activated |
| Do Not Call List Checker (DNC) | `dnc_batch` | phone_file | File | identifier, activated |
| US & Canada Current Carrier Lookup | `us_carrier_premium_batch` | phone_file | File | identifier, number_type, carrier, city |
