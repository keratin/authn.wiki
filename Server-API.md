# Visibility

AuthN exposes both "public" and "private" endpoints.

Public endpoints are intended to receive traffic directly from a client, although you may certainly route that traffic through a gateway if you prefer. These endpoints rely on trusted HTTP Referer headers to prevent CSRF attacks. The Referer header was found to exist for [99.9% of users over HTTPS](http://seclab.stanford.edu/websec/csrf/csrf.pdf) (which you should be using anyway). V1.0 will also include support for a custom `AUTHN-AUDIENCE` header, intended for native clients.

Private endpoints are intended to receive only traffic from your application's backend. They require HTTP Basic Auth username and password, and should only be accessed over HTTPS (which you should be using anyway).

# JSON Envelope

Successful actions will be indicated with a HTTP 2xx code, and usually accompanied by a JSON response containing a `result` key.

Example:

    {
      "result": {
        "id_token": "..."
      }
    }

Failed actions will be indicated with a 4xx or 5xx HTTP code, and accompanied by a JSON response containing an `errors` key that maps to an array of `{field: , message: }` objects.

Example:

    {
      "errors" => [
        {"username": "USERNAME_TAKEN"},
        {"password": "PASSWORD_INSECURE"}
      ]
    }

# Endpoints

## Signup

Visibility: Public

`POST /accounts`

| Params | Type | Notes |
| ------ | ---- | ----------- |
| `username` | string | &nbsp; |
| `password` | string | &nbsp; |

### Success:

    201 Created

    {
      "result": {
        "id_token": "..."
      }
    }

### Failure

    422 Unprocessable Entity

    {
      "errors": [
        {"username": "USERNAME_MISSING"},
        {"username": "USERNAME_TAKEN"},
        {"password": "PASSWORD_MISSING"},
        {"password": "PASSWORD_INSECURE"}
      ]
    }

## Username Availability

Visibility: Public

`GET /accounts/available`

| Params | Type | Notes |
| ------ | ---- | ----------- |
| `username` | string | &nbsp; |

### Success:

    200 Ok

    {
      "result": true
    }

### Failure

    422 Unprocessable Entity

    {
      "errors": [
        {"username": "USERNAME_TAKEN"}
      ]
    }

## Archive Account

Visibility: Private

`DELETE /accounts/:id`

| Params | Type | Notes |
| ------ | ---- | ----------- |
| `id` | integer | available from the JWT `sub` claim |

### Success:

    200 Ok

### Failure:

    404 Not Found

## Login

Visibility: Public

`POST /sessions`

| Params | Type | Notes |
| ------ | ---- | ----------- |
| `username` | string | &nbsp; |
| `password` | string | &nbsp; |

### Success:

    201 Created

    {
      "result": {
        "id_token": "..."
      }
    }

### Failure:

    422 Unprocessable Entity

    {
      "errors": [
        {"credentials": "CREDENTIALS_FAILED"}
      ]
    }

## Refresh Session

Visibility: Public

`GET /sessions/refresh`

### Success:

    201 Created

    {
      "result": {
        "id_token": "..."
      }
    }

### Failure:

    401 Unauthorized

## Logout

Visibility: Public

`GET /sessions/logout`

### Success:

    302 Found
    Location: ...

### Failure:

    302 Found
    Location: ...

## Request Password Reset

Visibility: Public

`GET /password/edit`

| Params | Type | Notes |
| ------ | ---- | ----------- |
| `username` | string | &nbsp; |

### Success:

    200 Ok

A webhook will be posted to your application's password reset URI with a request body containing:

| Params | Type | Notes |
| ------ | ---- | ----------- |
| `account_id` | integer | Provided for your application to easily find the appropriate user. |
| `token` | JWT | Your application must deliver this to the user, usually by email. This JWT's audience is AuthN, and should be opaque to your application. |

### Failure:

    200 Ok

Errors: A, B, C

## Change Password

Visibility: Public

`PUT /password` or `PATCH /password`

| Params | Type | Notes |
| ------ | ---- | ----------- |
| `password` | string | &nbsp; |
| `token` | JWT | &nbsp; |

Returns: XYZ

Errors: A, B, C

## Service Configuration

Visibility: Public

`GET /configuration`

Returns: XYZ

## JSON Web Keys

Visibility: Public

`GET /jwks`

Returns: XYZ

## Service Stats

Visibility: Public

`GET /stats`

Returns: XYZ