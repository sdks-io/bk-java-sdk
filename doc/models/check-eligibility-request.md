
# Check Eligibility Request

'check-eligibility' Request - General Parameters

## Structure

`CheckEligibilityRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID. | String getMerchantId() | setMerchantId(String merchantId) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned consumer opt-in ID. | String getOptinId() | setOptinId(String optinId) |

## Example (as XML)

```xml
<check-eligibility-request>
  <merchant-id>merchant-id4</merchant-id>
  <country>country2</country>
  <merchant-optin-id>merchant-optin-id4</merchant-optin-id>
  <optin-id>optin-id0</optin-id>
</check-eligibility-request>
```

