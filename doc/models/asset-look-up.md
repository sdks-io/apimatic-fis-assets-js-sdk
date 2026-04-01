
# Asset Look Up

Asset Look up model

## Structure

`AssetLookUp`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `searchIdentifier` | `string \| null` | Required | Search Identifier<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` |
| `searchValue` | `string \| null` | Required | Search Value<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `2147483647` |
| `pageNumber` | `number` | Required | Page Number for pagination<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `asOfDate` | `string \| null \| undefined` | Optional | As of Date for filtering results |
| `assetType` | `string \| null \| undefined` | Optional | Type of the Asset<br><br>**Constraints**: *Maximum Length*: `1000` |
| `subAssetType` | `string \| null \| undefined` | Optional | Subtype of the Asset<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `100` |

## Example (as JSON)

```json
{
  "searchIdentifier": "CUSIP Number",
  "searchValue": "12345ABC",
  "pageNumber": 1,
  "asOfDate": "2025-05-25",
  "assetType": "Facility",
  "subAssetType": "Term Loan"
}
```

