# Airplanes

Using `airplanes` endpoint, you can get the information about Airplanes like Registration number, Production line, etc.

```java
AirplanesController airplanesController = client.getAirplanesController();
```

## Class Name

`AirplanesController`


# Get Airplanes

Retrieve airplane data

```java
CompletableFuture<AirplaneResponse> getAirplanesAsync(
    final String accessKey,
    final Integer limit,
    final Integer offset,
    final String iataTypeCode,
    final String registrationNumber)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataTypeCode` | `String` | Query, Optional | IATA type code |
| `registrationNumber` | `String` | Query, Optional | Aircraft registration number |

## Response Type

[`AirplaneResponse`](../../doc/models/airplane-response.md)

## Example Usage

```java
String accessKey = "access_key8";
Integer limit = 100;
Integer offset = 0;

airplanesController.getAirplanesAsync(accessKey, limit, offset, null, null).thenAccept(result -> {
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

