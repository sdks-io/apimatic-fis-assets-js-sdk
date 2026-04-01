
# Asset Request Result

Asset Request Result

## Structure

`AssetRequestResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestId` | `number \| undefined` | Optional | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `message` | `string \| null \| undefined` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "requestId": 123245,
  "message": "This is a test"
}
```

