# Asset Information

```ts
const assetInformationApi = new AssetInformationApi(client);
```

## Class Name

`AssetInformationApi`

## Methods

* [Search Identifiers](../../doc/controllers/asset-information.md#search-identifiers)
* [Get Code List](../../doc/controllers/asset-information.md#get-code-list)
* [Get Assets Lookup](../../doc/controllers/asset-information.md#get-assets-lookup)
* [Get Assets](../../doc/controllers/asset-information.md#get-assets)


# Search Identifiers

There is a maximum of 5 values that will be returned to the user. These are the available Search Identifiers used in the lookup API.

```ts
async searchIdentifiers(
  uuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SearchIdentifiers>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SearchIdentifiers`](../../doc/models/search-identifiers.md).

## Example Usage

```ts
const uuid = 'f6c7f7cc-a3d5-47dd-8788-7aa522a3cce1';

try {
  const response = await assetInformationApi.searchIdentifiers(uuid);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof BaseErrorModelError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 401 | Unauthorized | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 422 | Unprocessable Content | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 500 | Internal Server Error | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |


# Get Code List

Returns all results for the code type (i.e. country) entered. The results include codes and descriptions for the entered code type.

```ts
async getCodeList(
  uuid: string,
  codeType: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CodeAssetTypeList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `codeType` | `string` | Template, Required | Code Type<br><br>**Constraints**: *Maximum Length*: `25` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CodeAssetTypeList`](../../doc/models/code-asset-type-list.md).

## Example Usage

```ts
const uuid = 'b927d2df-32c2-4ff6-b95d-403258e438a3';

const codeType = 'ASSET_TYPE';

try {
  const response = await assetInformationApi.getCodeList(
    uuid,
    codeType
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof BaseErrorModelError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 401 | Unauthorized | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 422 | Unprocessable Content | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 500 | Internal Server Error | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |


# Get Assets Lookup

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search across multiple search identifiers(retrieved from the GET Search Identifiers API), with multiple asset ids.

```ts
async getAssetsLookup(
  uuid: string,
  body?: AssetLookUp,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetLookUpResult>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`AssetLookUp \| undefined`](../../doc/models/asset-look-up.md) | Body, Optional | input |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetLookUpResult`](../../doc/models/asset-look-up-result.md).

## Example Usage

```ts
const uuid = '73a20683-03f2-4425-8093-d757101d1746';

const body: AssetLookUp = {
  searchIdentifier: 'CUSIP Number',
  searchValue: '12345ABC',
  pageNumber: 1,
  asOfDate: '2025-05-25',
  assetType: 'Facility',
  subAssetType: 'Term Loan',
};

try {
  const response = await assetInformationApi.getAssetsLookup(
    uuid,
    body
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof BaseErrorModelError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 401 | Unauthorized | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 422 | Unprocessable Content | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 500 | Internal Server Error | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |


# Get Assets

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search multiple assets using their Asset ID.

```ts
async getAssets(
  uuid: string,
  assetIds: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Assets>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `assetIds` | `string` | Query, Required | semicolon separated asset id list<br><br>**Constraints**: *Maximum Length*: `2000` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Assets`](../../doc/models/assets.md).

## Example Usage

```ts
const uuid = '2603dd4d-d3ea-400c-842c-71288cc2c412';

const assetIds = '12345;67890';

try {
  const response = await assetInformationApi.getAssets(
    uuid,
    assetIds
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof BaseErrorModelError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 401 | Unauthorized | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 422 | Unprocessable Content | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |
| 500 | Internal Server Error | [`BaseErrorModelError`](../../doc/models/base-error-model-error.md) |

