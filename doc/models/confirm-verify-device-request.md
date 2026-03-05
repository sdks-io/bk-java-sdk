
# Confirm Verify Device Request

'confirm-verify-device' Request - General Parameters

## Structure

`ConfirmVerifyDeviceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `Otp` | `String` | Required | One-time PIN entered by the consumer. Minimum 4 characters.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `10` | String getOtp() | setOtp(String otp) |
| `VerifySessionId` | `long` | Required | Boku-assigned device verification session ID.<br><br>**Constraints**: `>= 1`, `<= 9.223372036854776E+18` | long getVerifySessionId() | setVerifySessionId(long verifySessionId) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |

## Example (as XML)

```xml
<confirm-verify-device-request>
  <merchant-id>merchant-id6</merchant-id>
  <merchant-request-id>merchant-request-id8</merchant-request-id>
  <otp>otp4</otp>
  <verify-session-id>58</verify-session-id>
  <country>country0</country>
  <merchant-optin-id>merchant-optin-id2</merchant-optin-id>
  <optin-id>optin-id8</optin-id>
</confirm-verify-device-request>
```

