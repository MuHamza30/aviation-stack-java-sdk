
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```java
import com.aviationstack.api.AviationstackClient;
import com.aviationstack.api.authentication.CustomQueryAuthenticationModel;
import com.aviationstack.api.exceptions.ApiException;
import java.io.IOException;

public class Program {
    public static void main(String[] args) {
        AviationstackClient client = new AviationstackClient.Builder()
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .customQueryAuthenticationCredentials(new CustomQueryAuthenticationModel.Builder(
                    "access_key"
                )
                .build())
            .build();

    }
}
```

## AviationstackClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getFlightsController()` | Provides access to Flights controller. | `FlightsController` |
| `getRoutesController()` | Provides access to Routes controller. | `RoutesController` |
| `getAirportsController()` | Provides access to Airports controller. | `AirportsController` |
| `getAirlinesController()` | Provides access to Airlines controller. | `AirlinesController` |
| `getAirplanesController()` | Provides access to Airplanes controller. | `AirplanesController` |
| `getAircraftTypesController()` | Provides access to AircraftTypes controller. | `AircraftTypesController` |
| `getTaxesController()` | Provides access to Taxes controller. | `TaxesController` |
| `getCitiesController()` | Provides access to Cities controller. | `CitiesController` |
| `getCountriesController()` | Provides access to Countries controller. | `CountriesController` |
| `getFlightSchedulesController()` | Provides access to FlightSchedules controller. | `FlightSchedulesController` |
| `getFlightFutureSchedulesController()` | Provides access to FlightFutureSchedules controller. | `FlightFutureSchedulesController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getCustomQueryAuthenticationCredentials()` | The credentials to use with CustomQueryAuthentication. | [`CustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

