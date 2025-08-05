# Aircraft Types

```java
AircraftTypesController aircraftTypesController = client.getAircraftTypesController();
```

## Class Name

`AircraftTypesController`


# Get Aircraft Types

Retrieve aircraft type data

```java
CompletableFuture<AircraftTypeResponse> getAircraftTypesAsync(
    final String accessKey,
    final Integer limit,
    final Integer offset,
    final String iataCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataCode` | `String` | Query, Optional | IATA code of the aircraft type |

## Response Type

[`AircraftTypeResponse`](../../doc/models/aircraft-type-response.md)

## Example Usage

```java
String accessKey = "access_key8";
Integer limit = 100;
Integer offset = 0;

aircraftTypesController.getAircraftTypesAsync(accessKey, limit, offset, null).thenAccept(result -> {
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

