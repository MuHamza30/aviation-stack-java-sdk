# Flight Future Schedules

```java
FlightFutureSchedulesController flightFutureSchedulesController = client.getFlightFutureSchedulesController();
```

## Class Name

`FlightFutureSchedulesController`


# Get Future Flight Schedules

Retrieve future flight schedule information for a specific airport and date

```java
CompletableFuture<FlightScheduleResponse> getFutureFlightSchedulesAsync(
    final String accessKey,
    final String iataCode,
    final TypeEnum type,
    final LocalDate date,
    final Integer limit,
    final Integer offset)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `iataCode` | `String` | Template, Required | [Required] The IATA code of the airport you'd like to request data from. Example: JFK,DXB. |
| `type` | [`TypeEnum`](../../doc/models/type-enum.md) | Template, Required | [Required] Airport schedule type. Available values: departure or arrival. |
| `date` | `LocalDate` | Template, Required | [Required] Filter your results by providing a flight date in the format YYYY-MM-DD. |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |

## Response Type

[`FlightScheduleResponse`](../../doc/models/flight-schedule-response.md)

## Example Usage

```java
String accessKey = "access_key8";
String iataCode = "iata_code4";
TypeEnum type = TypeEnum.DEPARTURE;
LocalDate date = DateTimeHelper.fromSimpleDate("2016-03-13");
Integer limit = 100;
Integer offset = 0;

flightFutureSchedulesController.getFutureFlightSchedulesAsync(accessKey, iataCode, type, date, limit, offset).thenAccept(result -> {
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

