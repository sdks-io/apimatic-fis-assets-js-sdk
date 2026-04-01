
# Asset Request Status

Asset Request Status

## Structure

`AssetRequestStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `string \| null \| undefined` | Optional | Status of the asset request<br><br>**Constraints**: *Maximum Length*: `10` |
| `assetId` | `number \| null \| undefined` | Optional | ID of the associated asset<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `comments` | `string \| null \| undefined` | Optional | Comments related to the asset request<br><br>**Constraints**: *Maximum Length*: `1000` |
| `issuerId` | `number \| null \| undefined` | Optional | ID of the issuer<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `requestId` | `number \| null \| undefined` | Optional | ID of the asset request (ignored in XML serialization)<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `message` | `string \| null \| undefined` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "status": "Pending",
  "assetId": 12345,
  "comments": "This is a test.",
  "issuerId": 123244,
  "requestId": 123244,
  "message": "This is a test"
}
```

