The Akvo Flow API uses [OpenID connect](http://openid.net/connect/) for authentication.

```sh
curl -s \
     -d "client_id=curl" \
     -d "username=<your email>" \
     -d "password=<your password>" \
     -d "grant_type=password" \
     -d "scope=openid" \
     "https://login.akvo.org/auth/realms/akvo/protocol/openid-connect/token"
```

```json
{
  "access_token": "eyJhbG...",
  "refresh_token": "eyJhbG..."
}
```

The `access_token` is the token that should be used in the Akvo Flow `Authentication` header. This token is relatively short lived but can be refreshed (in order to get a new access token without the need for user credentials) using the `refresh_token`:

```sh
curl -s \
     -d "client_id=curl" \
     -d "refresh_token=eyJhbG..." \
     -d "grant_type=refresh_token" \
     -d "scope=openid" \
     "https://login.akvo.org/auth/realms/akvo/protocol/openid-connect/token"
```

