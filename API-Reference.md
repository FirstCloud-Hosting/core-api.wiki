## API Reference

The core-API is organized around REST. Our API returns JSON-encoded responses, and uses standard HTTP response codes and authentication.

The default URL of API is : https://API_DOMAIN/1.0/

### Authentication

The core-API uses user accounts or API keys to authenticate users or applications and returns a token.

### Application Authentication

To authenticate application uses /authenticationApp URL.

#### Type: GET (Get if current token is valid)
* Endpoint: /authenticationApp
* Required parameters:
>     token: (string) The current token
* Response:
>      Success:
>         status: 200
>         data: 
>             user_id (UUID)
>      Error:
>         status: 100
>         message: (string) Detailed error information 
