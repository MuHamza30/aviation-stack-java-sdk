# Airports

To get data about Airports across the globe, you can use the API's `airports` endpoint.

```java
AirportsController airportsController = client.getAirportsController();
```

## Class Name

`AirportsController`


# Get Airports

Retrieve airport data

```java
CompletableFuture<AirportResponse> getAirportsAsync(
    final String accessKey,
    final Integer limit,
    final Integer offset,
    final String iataCode,
    final String icaoCode,
    final String countryCode,
    final String cityName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataCode` | `String` | Query, Optional | IATA code of the airport |
| `icaoCode` | `String` | Query, Optional | ICAO code of the airport |
| `countryCode` | `String` | Query, Optional | Country code |
| `cityName` | `String` | Query, Optional | City name |

## Response Type

[`AirportResponse`](../../doc/models/airport-response.md)

## Example Usage

```java
String accessKey = "access_key8";
Integer limit = 100;
Integer offset = 0;

airportsController.getAirportsAsync(accessKey, limit, offset, null, null, null, null).thenAccept(result -> {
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

