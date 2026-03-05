
# Forex Response

## Structure

`ForexResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantId() | setMerchantId(String merchantId) |
| `Result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. | Result getResult() | setResult(Result result) |
| `ExchangeRate` | `Double` | Optional | Latest available foreign exchange rate between source and destination currency. | Double getExchangeRate() | setExchangeRate(Double exchangeRate) |
| `From` | `String` | Optional | Source ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getFrom() | setFrom(String from) |
| `To` | `String` | Optional | Destination ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` | String getTo() | setTo(String to) |

## Example (as XML)

```xml
<forex-response>
  <merchant-id>merchant-id4</merchant-id>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <exchange-rate>225.08</exchange-rate>
  <from>from4</from>
  <to>to8</to>
</forex-response>
```

