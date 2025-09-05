# Countries

Using `countries` endpoint, you can look up at destination countries.

```java
CountriesController countriesController = client.getCountriesController();
```

## Class Name

`CountriesController`


# Get Countries

Retrieve country data

```java
CompletableFuture<CountryResponse> getCountriesAsync(
    final Integer limit,
    final Integer offset,
    final String countryCode,
    final String countryName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `countryCode` | `String` | Query, Optional | Country code |
| `countryName` | `String` | Query, Optional | Country name |

## Response Type

[`CountryResponse`](../../doc/models/country-response.md)

## Example Usage

```java
Integer limit = 100;
Integer offset = 0;

countriesController.getCountriesAsync(limit, offset, null, null).thenAccept(result -> {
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

