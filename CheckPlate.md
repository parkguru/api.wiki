Checks if a vehicle plate is booked at authenticated venue for a given date and time.

**Authorization**

Use JWT Token adding the HTTP Header

    Authorization: bearer {Received JTW Token}

**Request**

    POST https://api.parkguru.com/api/v1/CheckPlate/
    {
        "Plate": "Vehicle Plate",
        "EpochTime": "The Date and time to be searched"
    }

**Request Parameters**

|Field|Type|Description|
|---- | ------------ | ------------|
|Plate|String|The Vehicle plate or part of it|
|EpochTime|Integer|The Date and time to be searched. Parameter is optional, missing or zero value means current datetime|


**Response**

    HTTP/1.1 200 OK if vehicle plate is booked

    HTTP/1.1 404 Not found if not booked
    

