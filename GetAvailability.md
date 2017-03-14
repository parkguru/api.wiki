Get the availability state of the authenticated Venue.

**Authorization**

Use JWT Token adding the HTTP Header

    Authorization: bearer {Received JTW Token}

**Request**

    GET /api/v1/GetAvailability/
    {
        "EpochTime": "The Date and time to be used"
    }

**Request Parameters**

|Field|Type|Description|
|---- | ------------ | ------------|
|EpochTime|Long|The Date and time to be used. Parameter is optional, missing or zero value means current datetime|
