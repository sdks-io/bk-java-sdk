
# Account Profile Selector

Account Profile Selector - General elements

## Structure

`AccountProfileSelector`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Acr` | `String` | Optional | Issuer's charge token. | String getAcr() | setAcr(String acr) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `Msisdn` | `String` | Optional | Consumer's mobile phone number normalized into international MSISDN format: country code + mobile phone number | String getMsisdn() | setMsisdn(String msisdn) |
| `NetworkId` | `String` | Optional | Carrier payment method's Network ID. | String getNetworkId() | setNetworkId(String networkId) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID. | String getOptinId() | setOptinId(String optinId) |

## Example (as XML)

```xml
<AccountProfileSelector optin-id="FAHVkwAAABNDTgAAAAAAAA" msisdn="15555551212" acr="" network-id="my-network">
  <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
</AccountProfileSelector>
```

