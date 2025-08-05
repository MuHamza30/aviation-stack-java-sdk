# Flights

In order to look up real-time or historical information about one or multiple flights, you can use the Aviationstack's `flights` endpoint.

```java
FlightsController flightsController = client.getFlightsController();
```

## Class Name

`FlightsController`


# Get Flights

Retrieve real-time and historical flight data

```java
CompletableFuture<FlightResponse> getFlightsAsync(
    final String accessKey,
    final Integer limit,
    final Integer offset,
    final String flightIata,
    final String flightIcao,
    final String airlineIata,
    final String airlineIcao,
    final String flightNumber,
    final String depIata,
    final String depIcao,
    final String arrIata,
    final String arrIcao,
    final FlightStatus2Enum flightStatus,
    final LocalDate date)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `limit` | `Integer` | Query, Optional | Number of results to return (max 1000)<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `flightIata` | `String` | Query, Optional | IATA code of the flight |
| `flightIcao` | `String` | Query, Optional | ICAO code of the flight |
| `airlineIata` | `String` | Query, Optional | IATA code of the airline |
| `airlineIcao` | `String` | Query, Optional | ICAO code of the airline |
| `flightNumber` | `String` | Query, Optional | Flight number |
| `depIata` | `String` | Query, Optional | IATA code of departure airport |
| `depIcao` | `String` | Query, Optional | ICAO code of departure airport |
| `arrIata` | `String` | Query, Optional | IATA code of arrival airport |
| `arrIcao` | `String` | Query, Optional | ICAO code of arrival airport |
| `flightStatus` | [`FlightStatus2Enum`](../../doc/models/flight-status-2-enum.md) | Query, Optional | Status of the flight |
| `date` | `LocalDate` | Query, Optional | Date in YYYY-MM-DD format |

## Response Type

[`FlightResponse`](../../doc/models/flight-response.md)

## Example Usage

```java
String accessKey = "access_key8";
Integer limit = 100;
Integer offset = 0;

flightsController.getFlightsAsync(accessKey, limit, offset, null, null, null, null, null, null, null, null, null, null, null).thenAccept(result -> {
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
| 429 | Rate limit exceeded | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

