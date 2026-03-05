
# Begin Single Charge Response Hosted

## Structure

`BeginSingleChargeResponseHosted`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RedirectUrl` | `String` | Required | URL, where the user should be redirected to so the charge, can be authorized<br><br>**Constraints**: *Maximum Length*: `2048` | String getRedirectUrl() | setRedirectUrl(String redirectUrl) |
| `QrInfo` | [`BeginSingleChargeResponseQrInfo`](../../doc/models/begin-single-charge-response-qr-info.md) | Optional | - | BeginSingleChargeResponseQrInfo getQrInfo() | setQrInfo(BeginSingleChargeResponseQrInfo qrInfo) |

## Example (as XML)

```xml
<hosted>
  <redirect-url>https://www.superwallet.com/authorize</redirect-url>
  <qr-info>
    <source>source2</source>
    <type>qr-content</type>
  </qr-info>
</hosted>
```

