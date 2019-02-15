# Account API

- [Get Profile Information](#get-profile-information)

## Get Profile Information

This endpoint retrieves an account's profile information.

### HTTP Request

`GET https://sleepdata.org/api/v1/account/profile.json`

### Query Parameters

Parameter | Default | Description
----------|---------|------------
auth_token | `null` | Include to access account information, using token found at https://sleepdata.org/token.

### Curl Example

Get account information

```shell
curl -i https://sleepdata.org/api/v1/account/profile.json?auth_token=<AUTH_TOKEN>
```
The above command returns JSON structured like this:

```json
{  
   "authenticated":true,
   "username":"remomueller",
   "full_name":"Remo Mueller",
   "first_name":"Remo",
   "last_name":"Mueller",
   "email":"remomueller@example.com"
}
```

An unsuccessful authentication will result in the following response:

```json
{
   "authenticated":false
}
```