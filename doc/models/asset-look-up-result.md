
# Asset Look Up Result

Asset Lookup Result

## Structure

`AssetLookUpResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `totalCount` | `number \| null \| undefined` | Optional | Total count of assets available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `itemsPerPage` | `number \| null \| undefined` | Optional | Number of items displayed per page.<br><br>**Constraints**: `>= 0`, `<= 100` |
| `totalPages` | `number \| null \| undefined` | Optional | Total number of pages available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `pageNumber` | `number \| null \| undefined` | Optional | Current page number.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `countOnPage` | `number \| null \| undefined` | Optional | Number of assets on the current page.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `assets` | [`Asset[] \| null \| undefined`](../../doc/models/asset.md) | Optional | Asset list<br><br>**Constraints**: *Maximum Items*: `100` |
| `message` | `string \| null \| undefined` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "totalCount": 100,
  "itemsPerPage": 30,
  "totalPages": 300,
  "pageNumber": 1,
  "countOnPage": 30,
  "message": "This is a test"
}
```

