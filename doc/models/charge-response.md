
# Charge Response

'charge' Response - General Elements

## Structure

`ChargeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference.**_<br><br>**Constraints**: *Maximum Length*: `128` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `OptinId` | `String` | Required | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` | String getOptinId() | setOptinId(String optinId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `ChargeId` | `String` | Optional | Boku-generated unique ID for the charge.<br>If null, no charge was created (e.g., because the request was rejected).<br><br>**Constraints**: *Maximum Length*: `24` | String getChargeId() | setChargeId(String chargeId) |
| `ChargeStatus` | [`ChargeStatusEnum`](../../doc/models/charge-status-enum.md) | Optional | Status of the charge at the time this response was returned.<br><br>If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.<br>If null, no charge was created (e.g., because the request was rejected). | ChargeStatusEnum getChargeStatus() | setChargeStatus(ChargeStatusEnum chargeStatus) |
| `Country` | `String` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata. | String getMerchantData() | setMerchantData(String merchantData) |
| `NetworkId` | `String` | Optional | Issuer's Network ID.<br><br>**Constraints**: *Maximum Length*: `10` | String getNetworkId() | setNetworkId(String networkId) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `Settlement` | [`Settlement`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. | Settlement getSettlement() | setSettlement(Settlement settlement) |
| `Timestamp` | `String` | Optional | Time the request was received (format: 'YYYY-MM-DD hh:mm:ss').<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` | String getTimestamp() | setTimestamp(String timestamp) |

## Example (as XML)

```xml
<charge-response>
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
  <charge-id>b368363a00bbddbf794eba33</charge-id>
  <charge-status>success</charge-status>
  <merchant-data>TY235g897qWs</merchant-data>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002008</merchant-request-id>
  <merchant-transaction-id>9002005</merchant-transaction-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <country>GB</country>
  <network-id>gb-super</network-id>
</charge-response>
```

