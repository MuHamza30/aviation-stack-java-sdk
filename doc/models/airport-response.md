
# Airport Response

## Structure

`AirportResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Pagination` | [`Pagination`](../../doc/models/pagination.md) | Required | - | Pagination getPagination() | setPagination(Pagination pagination) |
| `Data` | [`List<Airport>`](../../doc/models/airport.md) | Required | - | List<Airport> getData() | setData(List<Airport> data) |

## Example (as JSON)

```json
{
  "pagination": {
    "limit": 80,
    "offset": 240,
    "count": 192,
    "total": 242
  },
  "data": [
    {
      "airport_name": "airport_name6",
      "iata_code": "iata_code4",
      "icao_code": "icao_code8",
      "latitude": 34.34,
      "longitude": 32.14
    }
  ]
}
```

