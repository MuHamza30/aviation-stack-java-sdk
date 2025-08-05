
# Airport

## Structure

`Airport`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AirportName` | `String` | Optional | Name of the airport | String getAirportName() | setAirportName(String airportName) |
| `IataCode` | `String` | Optional | IATA code of the airport | String getIataCode() | setIataCode(String iataCode) |
| `IcaoCode` | `String` | Optional | ICAO code of the airport | String getIcaoCode() | setIcaoCode(String icaoCode) |
| `Latitude` | `Double` | Optional | Latitude coordinate | Double getLatitude() | setLatitude(Double latitude) |
| `Longitude` | `Double` | Optional | Longitude coordinate | Double getLongitude() | setLongitude(Double longitude) |
| `GeonameId` | `String` | Optional | Geonames ID | String getGeonameId() | setGeonameId(String geonameId) |
| `Timezone` | `String` | Optional | Timezone | String getTimezone() | setTimezone(String timezone) |
| `Gmt` | `String` | Optional | GMT offset | String getGmt() | setGmt(String gmt) |
| `PhoneNumber` | `String` | Optional | Phone number | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |
| `CountryName` | `String` | Optional | Country name | String getCountryName() | setCountryName(String countryName) |
| `CountryCode` | `String` | Optional | Country code | String getCountryCode() | setCountryCode(String countryCode) |
| `Website` | `String` | Optional | Website URL | String getWebsite() | setWebsite(String website) |
| `Wikipedia` | `String` | Optional | Wikipedia URL | String getWikipedia() | setWikipedia(String wikipedia) |

## Example (as JSON)

```json
{
  "airport_name": "airport_name6",
  "iata_code": "iata_code4",
  "icao_code": "icao_code8",
  "latitude": 107.26,
  "longitude": 146.54
}
```

