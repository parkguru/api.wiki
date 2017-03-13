**Request**

    /Authorization/GetToken/
    {
        "grant_type": "password",
        "username": "Device ID",
        "client_id": "Client ID",
        "client_secret": "Client Secret",
        "": ""
    }

**Request Parameters**

|Field|Type|Description|
|---- | ------------ | ------------|
|grant_type|String|Use the String "password"|
|client_id|String|The API Credentials Client ID|
|client_secret|String|The API Credentials Client Secret|
|username|String|The Parking space "Device Id". You wiil find the "Device Id" for a Venue in Partner's administration under Venue->Availability Settings|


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