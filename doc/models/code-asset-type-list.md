
# Code Asset Type List

Code Asset Type List

## Structure

`CodeAssetTypeList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `codeType` | `string \| null \| undefined` | Optional | Code type<br><br>**Constraints**: *Maximum Length*: `25` |
| `codes` | [`CodeType[] \| null \| undefined`](../../doc/models/code-type.md) | Optional | Codes array<br><br>**Constraints**: *Maximum Items*: `500` |
| `assetTypes` | [`AssetType[] \| null \| undefined`](../../doc/models/asset-type.md) | Optional | Asset type array<br><br>**Constraints**: *Maximum Items*: `500` |
| `message` | `string \| null \| undefined` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "codeType": "ASSET_TYPE",
  "message": "This is a test",
  "codes": [
    {
      "code": "code0",
      "description": "description8"
    },
    {
      "code": "code0",
      "description": "description8"
    }
  ],
  "assetTypes": [
    {
      "assetType": "assetType0",
      "subAssetType": "subAssetType4"
    }
  ]
}
```

