# Cities

Using `cities` endpoint, you can look up at destination cities.

```java
CitiesController citiesController = client.getCitiesController();
```

## Class Name

`CitiesController`


# Get Cities

Retrieve city data

```java
CompletableFuture<CityResponse> getCitiesAsync(
    final String accessKey,
    final Integer limit,
    final Integer offset,
    final String countryCode,
    final String cityName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accessKey` | `String` | Query, Required | Your AviationStack API access key |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `countryCode` | `String` | Query, Optional | Country code |
| `cityName` | `String` | Query, Optional | City name |

## Response Type

[`CityResponse`](../../doc/models/city-response.md)

## Example Usage

```java
String accessKey = "access_key8";
Integer limit = 100;
Integer offset = 0;

citiesController.getCitiesAsync(accessKey, limit, offset, null, null).thenAccept(result -> {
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

