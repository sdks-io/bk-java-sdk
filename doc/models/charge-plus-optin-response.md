
# Charge Plus Optin Response

## Structure

`ChargePlusOptinResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Maximum Length*: `128` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `PaymentMethod` | `String` | Required | The payment method selected<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `BankId` | `String` | Optional | The Boku Bank ID selected by the consumer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getBankId() | setBankId(String bankId) |
| `ChargeId` | `String` | Optional | Boku-generated unique ID for the charge.<br>If null, no charge was created, e.g. because the request was rejected.<br><br>**Constraints**: *Maximum Length*: `24` | String getChargeId() | setChargeId(String chargeId) |
| `ChargeStatus` | [`ChargeStatusEnum`](../../doc/models/charge-status-enum.md) | Optional | Status of the charge at the time this response was returned.<br><br>If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.<br>If null, no charge was created (e.g., because the request was rejected). | ChargeStatusEnum getChargeStatus() | setChargeStatus(ChargeStatusEnum chargeStatus) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Hosted` | [`ChargePlusOptinResponseHosted`](../../doc/models/charge-plus-optin-response-hosted.md) | Optional | - | ChargePlusOptinResponseHosted getHosted() | setHosted(ChargePlusOptinResponseHosted hosted) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata | String getMerchantData() | setMerchantData(String merchantData) |
| `OptinId` | `String` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `OptinState` | [`OptinState`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned | OptinState getOptinState() | setOptinState(OptinState optinState) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `Timestamp` | `String` | Optional | Time request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |

## Example (as XML)

```xml
<charge-plus-optin-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <timestamp>2020-10-06 21:22:01</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1602044513536</merchant-request-id>
  <merchant-transaction-id>1602044514238</merchant-transaction-id>
  <charge-id>6n2nmozqd4s0y485gh711o2z</charge-id>
  <charge-status>in-progress</charge-status>
  <country>GB</country>
  <payment-method>superwallet</payment-method>
  <hosted>
    <redirect-url>https://www.superwallet.com/authorize</redirect-url>
  </hosted>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-state>
    <optin-status>pending-validate</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
  </optin-state>
  <bank-id>bank-id6</bank-id>
</charge-plus-optin-response>
```

