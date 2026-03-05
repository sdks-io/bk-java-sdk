
# Resend Otp Request

'otp-resend' Request

## Structure

`ResendOtpRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |
| `OptinRequestId` | `String` | Optional | The merchant-assigned ID used as `merchant-request-id` in the original opt-in call, carrier-gw URL, or silent-mo SMS.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinRequestId() | setOptinRequestId(String optinRequestId) |
| `VerifySessionId` | `Long` | Optional | Boku-assigned device verification session ID.<br><br>**Constraints**: `>= 1`, `<= 9.223372036854776E+18` | Long getVerifySessionId() | setVerifySessionId(Long verifySessionId) |

## Example (as XML)

```xml
<resend-otp-request>
  <country>GB</country>
  <merchant-id>my-merchant</merchant-id>
  <merchant-request-id>2032405</merchant-request-id>
  <optin-id>436278</optin-id>
  <optin-request-id>jhkl5438kk4</optin-request-id>
  <verify-session-id>5437890456</verify-session-id>
  <merchant-optin-id>merchant-optin-id2</merchant-optin-id>
</resend-otp-request>
```

