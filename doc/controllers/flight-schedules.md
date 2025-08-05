# Flight Schedules

```java
FlightSchedulesController flightSchedulesController = client.getFlightSchedulesController();
```

## Class Name

`FlightSchedulesController`


# Get Flight Schedules

Retrieve flight schedule information for a specific airport

```java
CompletableFuture<FlightScheduleResponse> getFlightSchedulesAsync(
    final String accessKey,
    final String iataCode,
    final TypeEnum type,
    final Integer limit,
    final Integer offset)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `iataCode` | `String` | Template, Required | [Required] The IATA code of the airport you'd like to request data from. Example: JFK,DXB. |
| `type` | [`TypeEnum`](../../doc/models/type-enum.md) | Template, Required | [Required] Airport schedule type. Available values: departure or arrival. |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |

## Response Type

[`FlightScheduleResponse`](../../doc/models/flight-schedule-response.md)

## Example Usage

```java
String accessKey = "access_key8";
String iataCode = "iata_code4";
TypeEnum type = TypeEnum.DEPARTURE;
Integer limit = 100;
Integer offset = 0;

flightSchedulesController.getFlightSchedulesAsync(accessKey, iataCode, type, limit, offset).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

