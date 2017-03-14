API calls require the caller to be authorized, the client needs to first obtain a JWT token, this is achieved by a request to the "Get Authentication Token" endpoint supplying a set of API credentials(Client ID and Secret) plus a Venue's Device ID. From here on all calls that require authentication will have to include an "Authorization" header with value "bearer" followed by the JWT token.

**Request**

    POST https://api.parkguru.com/Authorization/GetToken/
    {
        "grant_type": "password",
        "username": "Device ID",
        "client_id": "Client ID",
        "client_secret": "Client Secret"
    }

**Request Parameters**

|Field|Type|Description|
|---- | ------------ | ------------|
|grant_type|String|Use the String "password"|
|client_id|String|The API Credentials Client ID|
|client_secret|String|The API Credentials Client Secret|
|username|String|The Parking space "Device Id". You will find the "Device Id" for a Venue in Partner's administration under Venue->Availability Settings|


**Response**

    HTTP/1.1 200 OK
    {
      "access_token": "9g0sWBX_2MMPY4zxOXt0yNEanhdN98u96F_N3yo...",
      "token_type": "bearer",
      "expires_in": 31535999,
      ".issued": "Wed, 08 Mar 2017 15:52:30 GMT",
      ".expires": "Thu, 08 Mar 2018 15:52:30 GMT"
    }

**Response Parameters**

|Field|Type|Description|
|---- | ------------ | ------------|
|access_token|String|The JWT token to be used to authenticate future API calls|
|token_type|String|"bearer" as JWT token type|
|expires_in|int|The JWT Token expiration in seconds|
|.issued|String|The JWT Token issued DateTime|
|.expires|String|The JWT Token expiration DateTime|

The returned access_token parameter should be used on every future API call as HTTP Header in form:

    Authorization: bearer 9g0sWBX_2MMPY4zxOXt0yNEanhdN98u96F_N3yo...

The token is set to expire after a given amount of time. When the token has expired it won't be accepted and a new token needs to be obtained through the above procedure. You will receive HTTP Status code 401 on API calls when token expires. You don't need to wait for the server to reject your token to know it's expired since it contains the expiry time since this is reported by the response to the create token request.