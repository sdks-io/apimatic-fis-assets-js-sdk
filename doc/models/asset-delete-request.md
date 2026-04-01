
# Asset Delete Request

Delete Asset Request

## Structure

`AssetDeleteRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestId` | `number` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `comments` | `string \| null \| undefined` | Optional | Comments<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "comments": "This is a test."
}
```

