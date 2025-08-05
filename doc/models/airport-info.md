
# Airport Info

## Structure

`AirportInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Airport` | `String` | Optional | Airport name | String getAirport() | setAirport(String airport) |
| `Timezone` | `String` | Optional | Timezone | String getTimezone() | setTimezone(String timezone) |
| `Iata` | `String` | Optional | IATA code | String getIata() | setIata(String iata) |
| `Icao` | `String` | Optional | ICAO code | String getIcao() | setIcao(String icao) |
| `Terminal` | `String` | Optional | Terminal | String getTerminal() | setTerminal(String terminal) |
| `Gate` | `String` | Optional | Gate | String getGate() | setGate(String gate) |
| `Delay` | `Integer` | Optional | Delay in minutes | Integer getDelay() | setDelay(Integer delay) |
| `Scheduled` | `LocalDateTime` | Optional | Scheduled time | LocalDateTime getScheduled() | setScheduled(LocalDateTime scheduled) |
| `Estimated` | `LocalDateTime` | Optional | Estimated time | LocalDateTime getEstimated() | setEstimated(LocalDateTime estimated) |
| `Actual` | `LocalDateTime` | Optional | Actual time | LocalDateTime getActual() | setActual(LocalDateTime actual) |
| `EstimatedRunway` | `LocalDateTime` | Optional | Estimated runway time | LocalDateTime getEstimatedRunway() | setEstimatedRunway(LocalDateTime estimatedRunway) |
| `ActualRunway` | `LocalDateTime` | Optional | Actual runway time | LocalDateTime getActualRunway() | setActualRunway(LocalDateTime actualRunway) |

## Example (as JSON)

```json
{
  "airport": "airport2",
  "timezone": "timezone6",
  "iata": "iata0",
  "icao": "icao0",
  "terminal": "terminal4"
}
```

