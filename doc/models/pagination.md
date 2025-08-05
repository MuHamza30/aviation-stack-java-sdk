
# Pagination

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Limit` | `int` | Required | Number of results per page | int getLimit() | setLimit(int limit) |
| `Offset` | `int` | Required | Number of results skipped | int getOffset() | setOffset(int offset) |
| `Count` | `int` | Required | Total number of results | int getCount() | setCount(int count) |
| `Total` | `int` | Required | Total number of available results | int getTotal() | setTotal(int total) |

## Example (as JSON)

```json
{
  "limit": 66,
  "offset": 162,
  "count": 210,
  "total": 160
}
```

