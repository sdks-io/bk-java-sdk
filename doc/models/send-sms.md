
# Send Sms

Describes an SMS to be sent from the client device.

## Structure

`SendSms`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Destination` | `String` | Optional | Destination address (short-code or phone number) to send the message to | String getDestination() | setDestination(String destination) |
| `Value` | `String` | Optional | Body of the message to be sent, containing placeholders that must be replaced before using | String getValue() | setValue(String value) |

## Example (as XML)

```xml
<SendSms destination="destination4">
  <value>value2</value>
</SendSms>
```

