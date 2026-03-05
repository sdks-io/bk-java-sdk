
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| country | `String` | Country code in ISO 3166-1-alpha-2 standard<br>*Default*: `"gb"` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.MERCHANT_TEST_ENVIRONMENT`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |

The API client can be initialized as follows:

```java
import com.boku.gbapi4stage.BokuDirectPaymentsAPIClient;
import com.boku.gbapi4stage.Environment;
import com.boku.gbapi4stage.exceptions.ApiException;
import javax.xml.bind.JAXBException;

public class Program {
    public static void main(String[] args) {
        BokuDirectPaymentsAPIClient client = new BokuDirectPaymentsAPIClient.Builder()
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .environment(Environment.MERCHANT_TEST_ENVIRONMENT)
            .country("gb")
            .build();

    }
}
```

## Boku Direct Payments APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getConsumerRegistrationController()` | Provides access to ConsumerRegistration controller. | `ConsumerRegistrationController` |
| `getChargeController()` | Provides access to Charge controller. | `ChargeController` |
| `getRefundController()` | Provides access to Refund controller. | `RefundController` |
| `getAccountResourcesController()` | Provides access to AccountResources controller. | `AccountResourcesController` |
| `getForexController()` | Provides access to Forex controller. | `ForexController` |
| `getFundCheckController()` | Provides access to FundCheck controller. | `FundCheckController` |
| `getConfigResourcesController()` | Provides access to ConfigResources controller. | `ConfigResourcesController` |
| `getSellerOfRecordController()` | Provides access to SellerOfRecord controller. | `SellerOfRecordController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getCountry()` | Country code in ISO 3166-1-alpha-2 standard | `String` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

