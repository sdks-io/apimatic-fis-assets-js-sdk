
# Getting Started with AssetMasterServices-Assets

## Introduction

The Assets API enables users to retrieve information related to assets. It enables users to query the search identifiers and query assets based on different criteria. The Asset APIs enable users to create new asset requests, edit or delete current asset requests, as well as check the status of their requests.

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install apimatic-fis-assets-sdk@0.0.1
```

For additional package details, see the [Npm page for the apimatic-fis-assets-sdk@0.0.1 npm](https://www.npmjs.com/package/apimatic-fis-assets-sdk/v/0.0.1).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `30000` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| bearerCredentials | [`BearerCredentials`](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The credential object for bearer |
| defaultCredentials | [`DefaultCredentials`](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/auth/oauth-2-implicit-grant.md) | The credential object for mDefault |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client, Environment, LogLevel } from 'apimatic-fis-assets-sdk';

const client = new Client({
  bearerCredentials: {
    'Authorization': 'Authorization'
  },
  defaultCredentials: {
    oauthClientId: 'OAuthClientId',
    oauthRedirectUri: 'OAuthRedirectUri'
  },
  timeout: 30000,
  environment: Environment.Production,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-fis-assets-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-fis-assets-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |
| Environment2 | - |

## Authorization

This API uses the following authentication schemes.

* [`Bearer (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)
* [`default (OAuth 2 Implicit Grant)`](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/auth/oauth-2-implicit-grant.md)

## List of APIs

* [Asset Information](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/controllers/asset-information.md)
* [Asset Request](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/controllers/asset-request.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/apimatic-fis-assets-js-sdk/tree/0.0.1/doc/api-error.md)

