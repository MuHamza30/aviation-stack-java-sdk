# Routes

The aviationstack API `routes` endpoint is capable of providing data about airline routes, updated every 24 hours.

```java
RoutesController routesController = client.getRoutesController();
```

## Class Name

`RoutesController`


# Get Routes

Retrieve airline route information

```java
CompletableFuture<RouteResponse> getRoutesAsync(
    final String accessKey,
    final Integer limit,
    final Integer offset,
    final String airlineIata,
    final String airlineIcao)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `airlineIata` | `String` | Query, Optional | IATA code of the airline |
| `airlineIcao` | `String` | Query, Optional | ICAO code of the airline |

## Response Type

[`RouteResponse`](../../doc/models/route-response.md)

## Example Usage

```java
String accessKey = "access_key8";
Integer limit = 100;
Integer offset = 0;

routesController.getRoutesAsync(accessKey, limit, offset, null, null).thenAccept(result -> {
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

