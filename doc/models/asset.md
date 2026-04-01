
# Asset

Asset

## Structure

`Asset`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetId` | `number \| undefined` | Optional | Asset ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `issuerBorrowerId` | `number \| undefined` | Optional | Issuer Borrower ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `issuerBorrowerName` | `string \| null \| undefined` | Optional | Issuer Borrower Name<br><br>**Constraints**: *Maximum Length*: `120` |
| `issuerCusip` | `string \| null \| undefined` | Optional | Issuer Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `issuerBloombergTicker` | `string \| null \| undefined` | Optional | Issuer Bloomberg Ticker<br><br>**Constraints**: *Maximum Length*: `24` |
| `assetType` | `string \| null \| undefined` | Optional | Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` |
| `subAssetType` | `string \| null \| undefined` | Optional | Sub Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` |
| `assetName` | `string \| null \| undefined` | Optional | Asset Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `cusip` | `string \| null \| undefined` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `isin` | `string \| null \| undefined` | Optional | International Securities Identification Number (ISIN) - unique twelve-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `12` |
| `lin` | `string \| null \| undefined` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` |
| `loanXId` | `string \| null \| undefined` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` |
| `bloombergId` | `string \| null \| undefined` | Optional | Bloomberg ID<br><br>**Constraints**: *Maximum Length*: `100` |
| `sedolId` | `string \| null \| undefined` | Optional | Stock Exchange Daily Official List (SEDOL) ID - seven-character ID code assigned to securities listed on the London Stock Exchange and other UK exchanges<br><br>**Constraints**: *Maximum Length*: `100` |
| `securityLevel` | `string \| null \| undefined` | Optional | Security Level<br><br>**Constraints**: *Maximum Length*: `4` |
| `securityLevelDescription` | `string \| null \| undefined` | Optional | Security Level Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `lienType` | `string \| null \| undefined` | Optional | Lien Type<br><br>**Constraints**: *Maximum Length*: `4` |
| `lienTypeDescription` | `string \| null \| undefined` | Optional | Lien Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `couponType` | `string \| null \| undefined` | Optional | Coupon Type<br><br>**Constraints**: *Maximum Length*: `1` |
| `couponTypeDescription` | `string \| null \| undefined` | Optional | Coupon Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `interestRateType` | `string \| null \| undefined` | Optional | Interest Rate Type<br><br>**Constraints**: *Maximum Length*: `1` |
| `interestRateTypeDescription` | `string \| null \| undefined` | Optional | Interest Rate Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `couponIndex` | `string \| null \| undefined` | Optional | Coupon Index<br><br>**Constraints**: *Maximum Length*: `2` |
| `couponIndexDescription` | `string \| null \| undefined` | Optional | Coupon Index Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `effectiveDate` | `string \| null \| undefined` | Optional | Effective Date |
| `issueDate` | `string \| null \| undefined` | Optional | Issue Date |
| `liborSpread` | `number \| null \| undefined` | Optional | London Interbank Offered Rate (LIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `primeSpread` | `number \| null \| undefined` | Optional | Prime Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `eurIborSpread` | `number \| null \| undefined` | Optional | Euro Interbank Offered Rate (EURIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `stiborSpread` | `number \| null \| undefined` | Optional | Stockholm Interbank Offered Rate (STIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `fedFundsSpread` | `number \| null \| undefined` | Optional | Federal Funds Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sofrSpread` | `number \| null \| undefined` | Optional | Secured Overnight Financing Rate (SOFR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sonaSpread` | `number \| null \| undefined` | Optional | Sterling Overnight Index Average (SONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `estrSpread` | `number \| null \| undefined` | Optional | Euro Short-Term Rate (ESTR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `tonaSpread` | `number \| null \| undefined` | Optional | Tokyo Overnight Average (TONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sarnSpread` | `number \| null \| undefined` | Optional | Swiss Average Rate Overnight (SARN) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `bsbySpread` | `number \| null \| undefined` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `liborFloor` | `number \| null \| undefined` | Optional | London Interbank Offered Rate (LIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `primeFloor` | `number \| null \| undefined` | Optional | Prime Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `eurIborFloor` | `number \| null \| undefined` | Optional | Euro Interbank Offered Rate (EURIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `stiborFloor` | `number \| null \| undefined` | Optional | Stockholm Interbank Offered Rate (STIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `fedFundsFloor` | `number \| null \| undefined` | Optional | Federal Funds Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sofrFloor` | `number \| null \| undefined` | Optional | Secured Overnight Financing Rate (SOFR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sonaFloor` | `number \| null \| undefined` | Optional | Sterling Overnight Index Average (SONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `estrFloor` | `number \| null \| undefined` | Optional | Euro Short-Term Rate (ESTR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `tonaFloor` | `number \| null \| undefined` | Optional | Tokyo Overnight Average (TONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sarnFloor` | `number \| null \| undefined` | Optional | Swiss Average Rate Overnight (SARN) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `bsbyFloor` | `number \| null \| undefined` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sofrCurrentSpreadAdjustment` | `number \| null \| undefined` | Optional | Secured Overnight Financing Rate (SOFR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sonaCurrentSpreadAdjustment` | `number \| null \| undefined` | Optional | Sterling Overnight Index Average (SONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `estrCurrentSpreadAdjustment` | `number \| null \| undefined` | Optional | Euro Short-Term Rate (ESTR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `tonaCurrentSpreadAdjustment` | `number \| null \| undefined` | Optional | Tokyo Overnight Average (TONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `sarnCurrentSpreadAdjustment` | `number \| null \| undefined` | Optional | Swiss Average Rate Overnight (SARN) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `bsbyCurrentSpreadAdjustment` | `number \| null \| undefined` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `currentCoupon` | `number \| null \| undefined` | Optional | Current Coupon<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `originalCommitmentAmount` | `number \| null \| undefined` | Optional | Original Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `globalCommitmentAmount` | `number \| null \| undefined` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `globalFundedAmount` | `number \| null \| undefined` | Optional | Global Funded Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `issuePrice` | `number \| null \| undefined` | Optional | Issue Price<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `currency` | `string \| null \| undefined` | Optional | Currency<br><br>**Constraints**: *Maximum Length*: `4` |
| `maturityDate` | `string \| null \| undefined` | Optional | Maturity Date |
| `assetStatus` | `string \| null \| undefined` | Optional | Asset Status<br><br>**Constraints**: *Maximum Length*: `100` |
| `assetStatusCode` | `string \| null \| undefined` | Optional | Asset Status Code<br><br>**Constraints**: *Maximum Length*: `4` |
| `countryCode` | `string \| null \| undefined` | Optional | Country Code<br><br>**Constraints**: *Maximum Length*: `3` |
| `countryName` | `string \| null \| undefined` | Optional | Country Name<br><br>**Constraints**: *Maximum Length*: `60` |
| `firstPaymentDate` | `string \| null \| undefined` | Optional | First Payment Date |
| `interestAccrualBeginDate` | `string \| null \| undefined` | Optional | Interest Accrual Begin Date |
| `interestAccrualMethod` | `string \| null \| undefined` | Optional | Interest Accrual Method<br><br>**Constraints**: *Maximum Length*: `4` |
| `interestAccrualMethodDescription` | `string \| null \| undefined` | Optional | Interest Accrual Method Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `interestPaymentPeriod` | `string \| null \| undefined` | Optional | Interest Payment Period<br><br>**Constraints**: *Maximum Length*: `4` |
| `interestPaymentPeriodDescription` | `string \| null \| undefined` | Optional | Interest Payment Period Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `pikAccrualRate` | `number \| null \| undefined` | Optional | Payment In Kind (PIK) Accrual Rate<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `businessDayRule` | `string \| null \| undefined` | Optional | Business Day Rule<br><br>**Constraints**: *Maximum Length*: `4` |
| `businessDayRuleDescription` | `string \| null \| undefined` | Optional | Business Day Rule Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `isDefaulted` | `boolean \| null \| undefined` | Optional | Is Defaulted |
| `defaultDate` | `string \| null \| undefined` | Optional | Default Date |
| `isCovenantLite` | `boolean \| null \| undefined` | Optional | Is Covenant Lite |
| `is144A` | `boolean \| null \| undefined` | Optional | Is 144A |
| `isEomPaying` | `boolean \| null \| undefined` | Optional | Is End Of Month Paying |

## Example (as JSON)

```json
{
  "assetId": 12345,
  "issuerBorrowerId": 12345,
  "issuerBorrowerName": "Dynegy Holdings Inc",
  "issuerCusip": "12345ABC",
  "issuerBloombergTicker": "AAABBB",
  "assetType": "Facility",
  "subAssetType": "Term Loan",
  "assetName": "Term Loan",
  "isin": "ABC1234EFG^",
  "lin": "ABC1234EFG^",
  "bloombergId": "ABC1234EFG^",
  "sedolId": "ABC1234EFG^",
  "securityLevel": "ABCD",
  "securityLevelDescription": "ABC1234EFG^",
  "lienTypeDescription": "First Lien",
  "couponType": "F",
  "couponTypeDescription": "Fixed",
  "interestRateType": "V",
  "interestRateTypeDescription": "Floating",
  "couponIndex": "PR",
  "couponIndexDescription": "Prime^",
  "effectiveDate": "2025-05-22",
  "issueDate": "2025-05-22",
  "liborSpread": 0.14,
  "primeSpread": 0.14,
  "eurIBORSpread": 0.14,
  "stiborSpread": 0.14,
  "fedFundsSpread": 0.14,
  "sofrSpread": 0.14,
  "sonaSpread": 0.14,
  "estrSpread": 0.14,
  "tonaSpread": 0.14,
  "sarnSpread": 0.14,
  "bsbySpread": 0.14,
  "liborFloor": 0.14,
  "primeFloor": 0.14,
  "eurIborFloor": 0.14,
  "stiborFloor": 0.14,
  "fedFundsFloor": 0.14,
  "sofrFloor": 0.14,
  "sonaFloor": 0.14,
  "estrFloor": 0.14,
  "tonaFloor": 0.14,
  "sarnFloor": 0.14,
  "bsbyFloor": 0.14,
  "sofrCurrentSpreadAdjustment": 0.14,
  "sonaCurrentSpreadAdjustment": 0.14,
  "estrCurrentSpreadAdjustment": 0.14,
  "tonaCurrentSpreadAdjustment": 0.14,
  "sarnCurrentSpreadAdjustment": 0.14,
  "bsbyCurrentSpreadAdjustment": 0.14,
  "currentCoupon": 0.14,
  "originalCommitmentAmount": 0.14,
  "globalCommitmentAmount": 0.14,
  "globalFundedAmount": 0.14,
  "issuePrice": 0.14,
  "currency": "USD",
  "maturityDate": "2025-05-22",
  "assetStatus": "Actively Maintained",
  "assetStatusCode": "A",
  "countryCode": "USA",
  "countryName": "United States of America",
  "firstPaymentDate": "2025-05-22",
  "interestAccrualBeginDate": "2025-05-22",
  "interestAccrualMethod": "A0",
  "interestAccrualMethodDescription": "Actual/360",
  "interestPaymentPeriod": "M001",
  "interestPaymentPeriodDescription": "1 Month",
  "pikAccrualRate": 0.14,
  "businessDayRule": "NBD",
  "businessDayRuleDescription": "Next Business Day",
  "isDefaulted": false,
  "defaultDate": "2025-05-22",
  "isCovenantLite": false,
  "is144A": false,
  "isEOMPaying": false
}
```

