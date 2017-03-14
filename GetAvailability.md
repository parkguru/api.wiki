Get the availability state of the authenticated Venue.

**Authorization**

Use JWT Token adding the HTTP Header

    Authorization: bearer {Received JTW Token}

**Request**

    GET https://api.parkguru.com/api/v1/GetAvailability/EpochTime={EpochTime}


**Request Parameters**

|Field|Type|Description|
|---- | ------------ | ------------|
|EpochTime|Integer|The Date and time to be used. Parameter is optional, missing or zero value means current datetime|

**Response**

    AvailabilityState

**Response Parameters**

|Field|Type|Description|
|---- | ------------ | ------------|
| |[AvailabilityState]([[Enums]])| |
