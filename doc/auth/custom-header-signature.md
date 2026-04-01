
# Custom Header Signature



Documentation for accessing and setting credentials for Bearer.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| Authorization | `string` | Please insert JWT with Bearer into field | `authorization` |



**Note:** Auth credentials can be set using `bearerCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'apimatic-fis-assets-sdk';

const client = new Client({
  bearerCredentials: {
    'Authorization': 'Authorization'
  },
});
```


