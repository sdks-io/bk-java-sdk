
# Validate Optin Request

'validate-optin' Request - General Parameters

## Structure

`ValidateOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinType` | [`OptinTypeEnum`](../../doc/models/optin-type-enum.md) | Required | Specifies which method to use to perform the opt-in. | OptinTypeEnum getOptinType() | setOptinType(OptinTypeEnum optinType) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinId() | setOptinId(String optinId) |
| `OptinRequestId` | `String` | Optional | The merchant-assigned ID used as `merchant-request-id` in the original opt-in request.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getOptinRequestId() | setOptinRequestId(String optinRequestId) |
| `Otp` | `String` | Optional | **Required if optin-type == OTP**.<br><br>One-time PIN entered by consumer. This parameter has a minimum size of 4 characters.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `10` | String getOtp() | setOtp(String otp) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |

## Example (as XML)

```xml
<validate-optin-request>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>2032405</merchant-request-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-type>hosted</optin-type>
  <merchant-optin-id>merchant-optin-id0</merchant-optin-id>
  <optin-request-id>optin-request-id0</optin-request-id>
  <otp>otp2</otp>
  <timeout></timeout>
</validate-optin-request>
```

