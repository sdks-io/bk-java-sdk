
# Confirm Optin Response

'confirm-optin' Response - General Elements

## Structure

`ConfirmOptinResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `OptinType` | [`OptinTypeEnum`](../../doc/models/optin-type-enum.md) | Required | Specifies which method to use to perform the opt-in. | OptinTypeEnum getOptinType() | setOptinType(OptinTypeEnum optinType) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `AccountProfile` | [`AccountProfile`](../../doc/models/account-profile.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of<br>our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Returned if result.status == OK and the include-account-profile flag in the request is not explicitly set to false. | AccountProfile getAccountProfile() | setAccountProfile(AccountProfile accountProfile) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `OptinRequestId` | `String` | Optional | The merchant-assigned ID used as 'merchant-request-id' in the original opt-in call.<br><br>**Constraints**: *Maximum Length*: `50` | String getOptinRequestId() | setOptinRequestId(String optinRequestId) |
| `OptinState` | [`OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | OptinState getOptinState() | setOptinState(OptinState optinState) |
| `PaymentMethod` | `String` | Optional | The payment method selected.<br><br>**Constraints**: *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `Timestamp` | `String` | Optional | Time the request was received ('YYYY-MM-DD hh:mm:ss')<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |

## Example (as XML)

```xml
<confirm-optin-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002004</merchant-request-id>
  <optin-request-id>1002001</optin-request-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-state>
    <optin-status>active</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <account-identifier>te****st@boku.com</account-identifier>
    <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
    <msisdn>msisdn8</msisdn>
    <msisdn-tail>msisdn-tail4</msisdn-tail>
  </optin-state>
  <optin-type>hosted</optin-type>
  <payment-method>superwallet</payment-method>
  <account-profile></account-profile>
</confirm-optin-response>
```

