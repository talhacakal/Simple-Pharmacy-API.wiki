# API Documentation


### Fetch all categories
 Returns all categories as json data
#### `GET` /category/getAll
Success Response : 
 * **Code:** 200
```json
[ { "categoryId": 1, "categoryName": "Tablet" } ]
```
Error Response : 
 * **Code:** 404 NOT FOUND
```json
{
    "httpStatus": "NOT_FOUND",
    "statusCode": 404,
    "message": "Record not found.",
    "zonedDateTime": "2022-03-18T16:01:14.8228139+03:00"
}
```
<br />

### Add
#### `POST` /category/save
*  **URL Params:** <br />
  categoryName=[String]

Success Response:
 * **Code:** 201
```json
{ "categoryId": 37, "categoryName": "Spray" }
```

Error Response:
 * **Code:** 409
When the category to be add is already exist:
```json
{
    "httpStatus": "CONFLICT",
    "statusCode": 409,
    "message": "Spray already exist",
    "zonedDateTime": "2022-03-18T17:43:47.7887142+03:00"
}
```
When categoryName is blank.
```json
{
    "httpStatus": "BAD_REQUEST",
    "statusCode": 400,
    "message": "save.categoryName: Name is mandatory",
    "zonedDateTime": "2022-03-18T17:48:56.4807137+03:00"
}
```



