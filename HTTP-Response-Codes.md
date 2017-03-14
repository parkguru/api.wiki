|HTTP Status|Description|
|---- | ------------|
|200|All OK|
|400|Bad request. If JSON supplied is not valid or JSON supplied is valid but the request is not complete or has errors, e.g a blank required parameter|
|401|Authorization HTTP Header is missing or JWT Token has expired|
|404|The requested item was not found|
|500|Unhandled Exception. Something went wrong temporary.|