# Asset Request

```ts
const assetRequestApi = new AssetRequestApi(client);
```

## Class Name

`AssetRequestApi`

## Methods

* [Update Asset Request](../../doc/controllers/asset-request.md#update-asset-request)
* [Create Asset Request](../../doc/controllers/asset-request.md#create-asset-request)
* [Delete Asset Request](../../doc/controllers/asset-request.md#delete-asset-request)
* [Get Asset Request](../../doc/controllers/asset-request.md#get-asset-request)


# Update Asset Request

For an asset request that has successfully posted through the Asset Request API, the user will be able to update any field of the asset request.

```ts
async updateAssetRequest(
  uuid: string,
  body?: AssetUpdateRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetRequestResult>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`AssetUpdateRequest \| undefined`](../../doc/models/asset-update-request.md) | Body, Optional | Asset request input |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```ts
const uuid = '60bd550c-3fea-4465-aa92-457c616e0bc8';

const body: AssetUpdateRequest = {
  requestId: 12345,
  issuerName: '1-800 Contacts',
  facilityName: 'Term Loan A',
  cusIpNumber: '123AB45C',
  linNumber: '123AB45C',
  loanXid: '123AB45C',
  globalCommitment: 10000000,
  spreadType: 'LIBOR',
  spread: 0.14,
  maturityDate: '2025-05-22',
  marketTradeType: 'PRI',
  privateFacility: false,
  comments: 'This is a test.',
  priority: 'Normal',
};

try {
  const response = await assetRequestApi.updateAssetRequest(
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


# Create Asset Request

Based on user supplied values a new asset request will be submitted. When successful a request ID will be returned to provide the user with the ability to search for the status or to delete the asset request.

```ts
async createAssetRequest(
  uuid: string,
  body?: AssetRequestInput,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetRequestResult>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`AssetRequestInput \| undefined`](../../doc/models/asset-request-input.md) | Body, Optional | Asset request input |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```ts
const uuid = 'b576d4f6-0deb-4b40-b9dd-16178216cbbd';

const body: AssetRequestInput = {
  issuerName: '1-800 Contacts',
  facilityName: 'Term Loan A',
  cusIpNumber: '123AB45C',
  linNumber: '123AB45C',
  loanXid: '123AB45C',
  globalCommitment: 10000000,
  spreadType: 'LIBOR',
  spread: 0.14,
  maturityDate: '2025-05-22',
  marketTradeType: 'PRI',
  privateFacility: false,
  comments: 'This is a test.',
  priority: 'Normal',
};

try {
  const response = await assetRequestApi.createAssetRequest(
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


# Delete Asset Request

The user will have the ability to cancel (delete) a new asset request. The user will be restricted to only those asset requests submitted by their organization.

```ts
async deleteAssetRequest(
  uuid: string,
  body?: AssetDeleteRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetRequestResult>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `body` | [`AssetDeleteRequest \| undefined`](../../doc/models/asset-delete-request.md) | Body, Optional | asset request for deletion |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```ts
const uuid = 'fbf5094c-accf-4fe1-b7da-4ce29a950c7d';

const body: AssetDeleteRequest = {
  requestId: 12345,
  comments: 'This is a test.',
};

try {
  const response = await assetRequestApi.deleteAssetRequest(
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


# Get Asset Request

For an asset request that has successfully posted, the user will be able to retrieve the current status of that asset. This will allow the user to follow the steps of the asset request process.

```ts
async getAssetRequest(
  uuid: string,
  requestId: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetRequestStatus>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string` | Header, Required | Unique request identifier |
| `requestId` | `number` | Template, Required | requestId<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetRequestStatus`](../../doc/models/asset-request-status.md).

## Example Usage

```ts
const uuid = 'e5a5532d-2479-46d2-bf99-e5f44022d922';

const requestId = 12345;

try {
  const response = await assetRequestApi.getAssetRequest(
    uuid,
    requestId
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

