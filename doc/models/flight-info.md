
# Flight Info

## Structure

`FlightInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Number` | `String` | Optional | Flight number | String getNumber() | setNumber(String number) |
| `Iata` | `String` | Optional | IATA code | String getIata() | setIata(String iata) |
| `Icao` | `String` | Optional | ICAO code | String getIcao() | setIcao(String icao) |
| `Codeshared` | `String` | Optional | Codeshare information | String getCodeshared() | setCodeshared(String codeshared) |

## Example (as JSON)

```json
{
  "number": "number0",
  "iata": "iata4",
  "icao": "icao6",
  "codeshared": "codeshared2"
}
```

