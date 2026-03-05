
# Optin Network

Specifies the set of networks to which the opt-in request is restricted.

## Structure

`OptinNetwork`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | Unique identifier for the network. | String getId() | setId(String id) |
| `Mcc` | `String` | Optional | Mobile country code (MCC) of the device, as defined by [ITU standards](http://en.wikipedia.org/wiki/Mobile_country_code). | String getMcc() | setMcc(String mcc) |
| `Mnc` | `String` | Optional | Mobile network code (MNC) of the device. | String getMnc() | setMnc(String mnc) |
| `Name` | `String` | Optional | Optional name for the network. Used only for debugging purposes; not stored or validated. | String getName() | setName(String name) |

## Example (as XML)

```xml
<OptinNetwork id="id2" mcc="mcc2" mnc="mnc6" name="name2"></OptinNetwork>
```

