# Overview
In kheir Blogger, we have multiple authentication to authenticate both volunteers and organizations. In addition, we use two types of authentication.

### 1. Session-based Authentication
This authentication is natively provided by Laravel. It's simple, easy to use and based on the concept of sessions. Authenticated volunteers can be checked by `Auth::user()` (it uses `Auth` facade) and authenticated organizations can be checked by `auth()->guard('organization')->check()`.

### 2. Token-based Authentication
Here, we use JSON Web Token (JWT) [jwt-auth package](https://github.com/tymondesigns/jwt-auth) and is mainly used for mobile application. Session-based authentication can be easily replaced by JWT as [an enhancement] (https://scotch.io/tutorials/the-ins-and-outs-of-token-based-authentication).

##### HTTP Requests for JWT
For any request than depends on JWT authentication, a token must be attached in the header as `x-access-token`. This token is acquired in the login process (The API will send back a JSON containing only the token as `token` on successful authentication). The token will expire in 60 minutes. For every request that has a valid token as header `x-access-token`, the token will be refreshed: old token is blacklisted and a new token is attached in the response header `x-access-token`. Thus, old token must be discarded and the new token is used instead.

# Middlewares
Middlewares are implemented to handle both authentication types. It will check for a token in the header or an authenticated volunteer/organization based on the current session. On failure, A JSON is returned (in case the request wants JSON or it is an AJAX request) or a redirection will occur (in any other case). On success, the request is injected with the authenticated volunteer/organization Eloquent model and then passes to the next phase.

### Available Middlewares
- Authenticate Organization
- Authenticate Volunteer
- Authenticate Validator
- Authenticate Admin
- Authenticate Organization or Volunteer

