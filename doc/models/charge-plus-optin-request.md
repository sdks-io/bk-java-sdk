
# Charge Plus Optin Request

'charge-plus-optin' Request - General Parameters

## Structure

`ChargePlusOptinRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeType` | `String` | Required, Constant | Type of charge<br><br>**Value**: `"hosted"` | String getChargeType() | setChargeType(String chargeType) |
| `Country` | `String` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `Currency` | `String` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `Hosted` | [`ChargePlusOptinRequestHosted`](../../doc/models/charge-plus-optin-request-hosted.md) | Required | - | ChargePlusOptinRequestHosted getHosted() | setHosted(ChargePlusOptinRequestHosted hosted) |
| `MerchantConsumerId` | `String` | Required | Unique identifier for the consumer, assigned by the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | String getMerchantConsumerId() | setMerchantConsumerId(String merchantConsumerId) |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `MerchantItemDescription` | `String` | Required | A description of the purchased item.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantItemDescription() | setMerchantItemDescription(String merchantItemDescription) |
| `MerchantRequestId` | `String` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantRequestId() | setMerchantRequestId(String merchantRequestId) |
| `MerchantTransactionId` | `String` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getMerchantTransactionId() | setMerchantTransactionId(String merchantTransactionId) |
| `NotificationUrl` | `String` | Required | Supplies the URL for Boku to send a notification once the charge is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `PaymentMethod` | `String` | Required | The payment method selected by the consumer.<br><br>Each wallet provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `TotalAmount` | `double` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` | double getTotalAmount() | setTotalAmount(double totalAmount) |
| `BankId` | `String` | Optional | The Boku Bank ID selected by the consumer.<br><br>_***Note: This field is required only for specific payment issuers. Please contact your Integration Manager to confirm whether it's needed for your integration.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | String getBankId() | setBankId(String bankId) |
| `ConsumerIpAddress` | `String` | Optional | The IP address of the consumer. Helps improve fraud detection by supporting internal risk checks and partner decisions. Supports IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `39` | String getConsumerIpAddress() | setConsumerIpAddress(String consumerIpAddress) |
| `ConsumerTransactionData` | `Map<String, String>` | Optional | - | Map<String, String> getConsumerTransactionData() | setConsumerTransactionData(Map<String, String> consumerTransactionData) |
| `MerchantData` | `String` | Optional | Merchant-supplied metadata. This metadata is returned in the 'charge-plus-optin' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` | String getMerchantData() | setMerchantData(String merchantData) |
| `MerchantOptinId` | `String` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | String getMerchantOptinId() | setMerchantOptinId(String merchantOptinId) |
| `OptinTerms` | [`OptinTerms`](../../doc/models/optin-terms.md) | Optional | Content defining the specific terms and conditions associated with this opt-in. This may include pricing details or user consent requirements presented to the end user during the opt-in flow. | OptinTerms getOptinTerms() | setOptinTerms(OptinTerms optinTerms) |
| `SellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. | SellerOfRecord getSellerOfRecord() | setSellerOfRecord(SellerOfRecord sellerOfRecord) |
| `SourceCountry` | `String` | Optional | - | String getSourceCountry() | setSourceCountry(String sourceCountry) |
| `Timeout` | [`Timeout`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response | Timeout getTimeout() | setTimeout(Timeout timeout) |

## Example (as XML)

```xml
<charge-plus-optin-request>
  <charge-type>hosted</charge-type>
  <country>country4</country>
  <currency>currency0</currency>
  <hosted>
    <forward-url>https://www.boku.com/forward</forward-url>
    <use-mobile-flow>false</use-mobile-flow>
  </hosted>
  <merchant-consumer-id>merchant-consumer-id4</merchant-consumer-id>
  <merchant-id>merchant-id2</merchant-id>
  <merchant-item-description>merchant-item-description4</merchant-item-description>
  <merchant-request-id>merchant-request-id8</merchant-request-id>
  <merchant-transaction-id>merchant-transaction-id4</merchant-transaction-id>
  <notification-url>notification-url6</notification-url>
  <payment-method>payment-method2</payment-method>
  <total-amount>10.82</total-amount>
  <terms>
    <optin-purpose>single-transaction</optin-purpose>
    <amount>12.34</amount>
    <currency>GBP</currency>
    <valid-through>2020-09-18T16:00:00</valid-through>
  </terms>
  <seller-of-record>
    <id>73tdolramou0m6jnqyb6pkk3</id>
  </seller-of-record>
  <timeout after="10000"></timeout>
  <bank-id>bank-id0</bank-id>
  <consumer-ip-address>consumer-ip-address8</consumer-ip-address>
  <consumer-transaction-data>
    <key0>consumer-transaction-data1</key0>
  </consumer-transaction-data>
  <merchant-data>merchant-data4</merchant-data>
  <merchant-optin-id>merchant-optin-id4</merchant-optin-id>
</charge-plus-optin-request>
```

