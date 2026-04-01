
# Asset Update Request

Update Asset Request

## Structure

`AssetUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestId` | `number` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `issuerName` | `string \| null \| undefined` | Optional | Issuer Name<br><br>**Constraints**: *Maximum Length*: `120` |
| `facilityName` | `string \| null \| undefined` | Optional | Facility Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `cusIpNumber` | `string \| null \| undefined` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `linNumber` | `string \| null \| undefined` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` |
| `loanXid` | `string \| null \| undefined` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` |
| `globalCommitment` | `number \| undefined` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 1`, `<= 7.922816251426434E+28` |
| `spreadType` | `string \| null \| undefined` | Optional | Spread Type<br><br>**Constraints**: *Maximum Length*: `15` |
| `spread` | `number \| null \| undefined` | Optional | Spread Value<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `maturityDate` | `string \| undefined` | Optional | Maturity Date |
| `marketTradeType` | `string \| null \| undefined` | Optional | Market Trade Type<br><br>**Constraints**: *Maximum Length*: `4` |
| `privateFacility` | `boolean \| undefined` | Optional | Private Facility Indicator |
| `comments` | `string \| null \| undefined` | Optional | Additional Comments<br><br>**Constraints**: *Maximum Length*: `1000` |
| `priority` | `string \| null \| undefined` | Optional | Priority Level<br><br>**Constraints**: *Maximum Length*: `10` |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "issuerName": "1-800 Contacts",
  "facilityName": "Term Loan A",
  "cusIpNumber": "123AB45C",
  "linNumber": "123AB45C",
  "loanXid": "123AB45C",
  "globalCommitment": 10000000,
  "spreadType": "LIBOR",
  "spread": 0.14,
  "maturityDate": "2025-05-22",
  "marketTradeType": "PRI",
  "privateFacility": false,
  "comments": "This is a test.",
  "priority": "Normal"
}
```

