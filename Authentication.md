A JWT token will be issued from the authentication API endpoint.

The user (i.e. the web client) will submit their username and password to the token endpoint.  Their username and password will be checked using the standard .NET Identity User Manager.  If validation is successful, a JWT token will be issued and the user will be logged in.

This package makes issuing a JWT token easy: https://www.nuget.org/packages/System.IdentityModel.Tokens.Jwt/.

* SignInManager.CheckPasswordSignInAsync - this takes the user and password
* Check the result, make sure they are not locked out, etc.
* Generate the refresh token, add the roles to the claims, store the refresh token (in the database?)
* Issue token

The client will need to implement the idea of access tokens and refresh tokens.

**Access token** - shorted live, ~5 minutes.  Whenever this expires, the client should request another token from the API using their refresh token.  The refresh token will be looked up in the database to ensure it is valid and a new refresh token and access token will be issued, effectively resetting any 'session' timeouts.

**Refresh Token** - longer lived, ~60+ minutes. This is effectively the session time. If a new refresh token is not requested within this time, it will expire. Whenever this token expires, it normally means the user has been idle or closed their browser for longer than the lifetime, therefore they will be logged out.

### API Endpoints
* ```POST /token { email, password }``` - check the username and password, create refresh token, clean up old refresh tokens, store new refresh token, issue to client.
* ```GET /token/refresh { refresh token, access token }``` - JwtSecurityTokenHandler.ValidateToken is used to validate the token the client sent. If that's fine, then we can generate the new tokens, remove the old refresh token from the database, store the new one, and issue to client.