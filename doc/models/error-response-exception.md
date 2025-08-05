
# Error Response Exception

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Error` | [`Error`](../../doc/models/error.md) | Required | - | Error getError() | setError(Error error) |

## Example (as JSON)

```json
{
  "error": {
    "code": "code2",
    "message": "message4",
    "details": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

