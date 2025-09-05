# Taxes

Using `taxes` endpoint, you can get the data about different aviation taxes.

```java
TaxesController taxesController = client.getTaxesController();
```

## Class Name

`TaxesController`


# Get Taxes

Retrieve aviation tax data

```java
CompletableFuture<TaxResponse> getTaxesAsync(
    final Integer limit,
    final Integer offset,
    final String iataCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `Integer` | Query, Optional | Number of results to return<br><br>**Default**: `100` |
| `offset` | `Integer` | Query, Optional | Number of results to skip<br><br>**Default**: `0` |
| `iataCode` | `String` | Query, Optional | IATA code |

## Response Type

[`TaxResponse`](../../doc/models/tax-response.md)

## Example Usage

```java
Integer limit = 100;
Integer offset = 0;

taxesController.getTaxesAsync(limit, offset, null).thenAccept(result -> {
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

