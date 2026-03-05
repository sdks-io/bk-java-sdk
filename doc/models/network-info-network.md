
# Network Info Network

## Structure

`NetworkInfoNetwork`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Required | - | String getCountry() | setCountry(String country) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Logo` | `String` | Optional | - | String getLogo() | setLogo(String logo) |
| `MccMncMappings` | [`List<MccMncMapping>`](../../doc/models/mcc-mnc-mapping.md) | Optional | - | List<MccMncMapping> getMccMncMappings() | setMccMncMappings(List<MccMncMapping> mccMncMappings) |
| `PaymentMethod` | `String` | Optional | - | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `Status` | [`StatusEnum`](../../doc/models/status-enum.md) | Optional | - | StatusEnum getStatus() | setStatus(StatusEnum status) |

## Example (as XML)

```xml
<NetworkInfoNetwork country="country4" id="id0" name="name0" logo="logo4" payment-method="payment-method2" status="pending">
  <mcc-mnc-mappings>
    <mcc-mnc-mappings mcc="mcc8" mnc="mnc0"></mcc-mnc-mappings>
  </mcc-mnc-mappings>
</NetworkInfoNetwork>
```

