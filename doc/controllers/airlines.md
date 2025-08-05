# Airlines

You can use the API's `airlines` endpoint to get data about airlines operating all over the world

```java
AirlinesController airlinesController = client.getAirlinesController();
```

## Class Name

`AirlinesController`


# Get Airlines

Retrieve airline data

```java
CompletableFuture<AirlineResponse> getAirlinesAsync(
    final String accessKey,
    final Integer limit,
    final Integer offset,
    final String iataCode,
    final String icaoCode,
    final String countryCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataCode` | `String` | Query, Optional | IATA code of the airline |
| `icaoCode` | `String` | Query, Optional | ICAO code of the airline |
| `countryCode` | `String` | Query, Optional | Country code |

## Response Type

[`AirlineResponse`](../../doc/models/airline-response.md)

## Example Usage

```java
String accessKey = "access_key8";
Integer limit = 100;
Integer offset = 0;

airlinesController.getAirlinesAsync(accessKey, limit, offset, null, null, null).thenAccept(result -> {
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

