The Akvo Flow API uses [OpenID connect](http://openid.net/connect/) for authentication.

In the following request call, replace `<user-email>` and `<user-password>` with your current Auht0 email and password. If you don't have any, you'll need to access your flow instance first `http://<flow-instance>.akvoflow.org/` (e.g:  http://uat1.akvoflow.org/), then click on create account to have your own Auth0 account

**Http call to get the `access_token`**

```sh
curl -s \
     -d "client_id=S6Pm0WF4LHONRPRKjepPXZoX1muXm1JS" \
     -d "username=<user-email>" \
     -d "password=<user-password>" \
     -d "audience=https://akvofoundation.eu.auth0.com/api/v2/" \
     -d "grant_type=password" \
     -d "scope=openid email" \
     "https://akvofoundation.eu.auth0.com/oauth/token"
```
**Response with `access_token` included**

```json
{
    "token_type": "Bearer",
    "expires_in": 86400,
    "scope": "openid email ....",
    "id_token": "eyJ0eXAiOiJKV1Q....",
    "access_token": "eyJ0eXAiOiJ...."
}
```

The `access_token` is the token that should be used in the Akvo Flow `Authorization` header. As you can check the token expires in `86400` seconds  (24 Hours)

**Using `access_token` on flow-api calls**

You can call now the flow-api entrypoints as usually. 


Example retrieving folders of uat1 `flow-organization-subdomain`. (replace `<ACCESS_TOKEN` with value obtained in previous http call)
```
curl --header "Content-Type: application/json" \
     --header "Accept: application/vnd.akvo.flow.v2+json" \
     --header "Authorization: Bearer <ACCESS_TOKEN>" \
     --request GET \
     --url "https://api-auth0.akvo.org/flow/orgs/uat1/folders?parent_id=0"

```

Here https://github.com/akvo/akvo-flow-api/wiki/Akvo-Flow-REST-API you can find all flow rest api documentation related
