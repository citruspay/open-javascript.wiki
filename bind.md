# Binding identified user to CitrusPay user

Binding is a 3 steps process:

1. get a subscription OAuth token for binding
2. do the user binding
3. get a OAuth token for user

## Get a subscription OAuth token

This is a webservice call
* `protocol` _HTTPS_
* `hostname` _admin.citruspay.com_ (live) or _sandboxadmin.citruspay.com_ (integration)
* `method` _POST_
* `path` _/oauth/token_
* `Content-Type` _application/x-www-form-urlencoded_
* `parameters`
  * `client_id` your subscription oauth client id
  * `client_secret` your subscription oauth client secret
  * `grant_type` _implicit_

The OAuth subscription token is the `access_token` attribute of the returned JSON object.

Example
```bash
curl -H 'Content-Type=application/x-www-form-urlencoded' \
     -d 'client_id=citrus-test-subscription' \
     -d 'client_secret=824d9fdd75344ef24b3042d05e31a90d' \
     -d 'grant_type=implicit' \
     -X POST 'https://sandboxadmin.citruspay.com/oauth/token'
```
Response
```json
```