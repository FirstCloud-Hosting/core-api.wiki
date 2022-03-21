## API Reference

The core-API is organized around REST. Our API returns JSON-encoded responses, and uses standard HTTP response codes and authentication.

The default URL of API is : https://API_DOMAIN/1.0/

### Authentication

The core-API uses user accounts or API keys to authenticate users or applications and returns a token.

### Application Authentication

To authenticate application uses /authenticationApp URL.

#### Type: GET (Get if current token is valid)
##### Request:
* Endpoint: /authenticationApp
* Required parameters:
>     token: (string) The current token
##### Response:
* Success:
>         status: 200
>         data: 
>             user_id (UUID)
* Error:
>         status: 100
>         message: (string) Detailed error information 

#### Type: POST (Authenticate application)
##### Request:
* Endpoint: /authenticationApp
* Required parameters:
>     organizationKey: (string) Organization Key (Common for all applications on same organization)
>     secretKey: (string) Secret Key (Unique key per application)
##### Response:
* Success:
>         status: 200
>         data:
>             token (string)
>             user_id (UUID)
>             group_id (UUID)
>             expiration (integer)
* Error:
>         status: 100
>         message: (string) Detailed error information
