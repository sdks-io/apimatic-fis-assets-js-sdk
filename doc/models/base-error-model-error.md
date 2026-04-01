
# Base Error Model Error

Base Error Model

*This model accepts additional fields of type unknown.*

## Structure

`BaseErrorModelError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| null \| undefined` | Optional | Type<br><br>**Constraints**: *Maximum Length*: `100` |
| `title` | `string \| null \| undefined` | Optional | Title<br><br>**Constraints**: *Maximum Length*: `100` |
| `details` | [`ValidationErrorModel[] \| null \| undefined`](../../doc/models/validation-error-model.md) | Optional | Details<br><br>**Constraints**: *Maximum Items*: `200` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "urn:fisglobal:api:error",
  "title": "Unprocessable request",
  "details": [
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    },
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

