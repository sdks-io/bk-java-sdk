
# Subscription

## Structure

`Subscription`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IsSubscription` | `boolean` | Required | True if the charge is for a subscription, false otherwise | boolean getIsSubscription() | setIsSubscription(boolean isSubscription) |
| `Period` | [`Period`](../../doc/models/period.md) | Optional | The period of the subscription (at which interval the consumer is being charged) | Period getPeriod() | setPeriod(Period period) |
| `Renewal` | `Boolean` | Optional | False if this is the first charge in a subscription, true if the charge is a renewal (second period onwards) | Boolean getRenewal() | setRenewal(Boolean renewal) |

## Example (as XML)

```xml
<subscription is-subscription="true">
  <period unit="month" count="1"></period>
  <renewal>true</renewal>
</subscription>
```

