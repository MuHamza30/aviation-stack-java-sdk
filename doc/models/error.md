
# Error

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | Error code | String getCode() | setCode(String code) |
| `Message` | `String` | Optional | Error message | String getMessage() | setMessage(String message) |
| `Details` | `Object` | Optional | Additional error details | Object getDetails() | setDetails(Object details) |

## Example (as JSON)

```json
{
  "code": "code2",
  "message": "message4",
  "details": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

