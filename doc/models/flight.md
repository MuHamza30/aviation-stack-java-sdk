
# Flight

## Structure

`Flight`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FlightDate` | `LocalDate` | Optional | Date of the flight | LocalDate getFlightDate() | setFlightDate(LocalDate flightDate) |
| `FlightStatus` | [`FlightStatusEnum`](../../doc/models/flight-status-enum.md) | Optional | Status of the flight | FlightStatusEnum getFlightStatus() | setFlightStatus(FlightStatusEnum flightStatus) |
| `Departure` | [`AirportInfo`](../../doc/models/airport-info.md) | Optional | - | AirportInfo getDeparture() | setDeparture(AirportInfo departure) |
| `Arrival` | [`AirportInfo`](../../doc/models/airport-info.md) | Optional | - | AirportInfo getArrival() | setArrival(AirportInfo arrival) |
| `Airline` | [`AirlineInfo`](../../doc/models/airline-info.md) | Optional | - | AirlineInfo getAirline() | setAirline(AirlineInfo airline) |
| `Flight` | [`FlightInfo`](../../doc/models/flight-info.md) | Optional | - | FlightInfo getFlight() | setFlight(FlightInfo flight) |
| `Aircraft` | [`AircraftInfo`](../../doc/models/aircraft-info.md) | Optional | - | AircraftInfo getAircraft() | setAircraft(AircraftInfo aircraft) |
| `Live` | [`LiveInfo`](../../doc/models/live-info.md) | Optional | - | LiveInfo getLive() | setLive(LiveInfo live) |

## Example (as JSON)

```json
{
  "flight_date": "2016-03-13",
  "flight_status": "scheduled",
  "departure": {
    "airport": "airport6",
    "timezone": "timezone0",
    "iata": "iata6",
    "icao": "icao4",
    "terminal": "terminal8"
  },
  "arrival": {
    "airport": "airport2",
    "timezone": "timezone6",
    "iata": "iata0",
    "icao": "icao0",
    "terminal": "terminal4"
  },
  "airline": {
    "name": "name2",
    "iata": "iata4",
    "icao": "icao4"
  }
}
```

