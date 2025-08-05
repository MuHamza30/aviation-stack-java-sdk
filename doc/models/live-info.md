
# Live Info

## Structure

`LiveInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Updated` | `LocalDateTime` | Optional | Last update time | LocalDateTime getUpdated() | setUpdated(LocalDateTime updated) |
| `Latitude` | `Double` | Optional | Current latitude | Double getLatitude() | setLatitude(Double latitude) |
| `Longitude` | `Double` | Optional | Current longitude | Double getLongitude() | setLongitude(Double longitude) |
| `Altitude` | `Double` | Optional | Current altitude | Double getAltitude() | setAltitude(Double altitude) |
| `Direction` | `Double` | Optional | Current direction | Double getDirection() | setDirection(Double direction) |
| `SpeedHorizontal` | `Double` | Optional | Horizontal speed | Double getSpeedHorizontal() | setSpeedHorizontal(Double speedHorizontal) |
| `SpeedVertical` | `Double` | Optional | Vertical speed | Double getSpeedVertical() | setSpeedVertical(Double speedVertical) |
| `IsGround` | `Boolean` | Optional | Whether aircraft is on ground | Boolean getIsGround() | setIsGround(Boolean isGround) |

## Example (as JSON)

```json
{
  "updated": "2016-03-13T12:52:32.123Z",
  "latitude": 51.58,
  "longitude": 49.38,
  "altitude": 168.94,
  "direction": 193.8
}
```

