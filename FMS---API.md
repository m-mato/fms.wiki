## About

FMS'S REST API is currently made of 3 resources for creating, getting and filtering feedback. 

All resources must contain authentication header. Currently there is no authorization system described, therefore valid tokens are mocked by "validTokenMock" value of ```X-FMS-Token``` header. If there is not correct value of ```X-FMS-Token``` header provided all service will respond with `401 Unauthorized`.

## Postman Collection

If you are using [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop)
as an development and testing tool you can easly
[import following collection](https://www.getpostman.com/collections/0fbf1ee76eb4b2450798)
containing examples of all 3 resources.

## Structure

Following list describes structure of all 3 resources.

#### POST feedback - /fms/feedback
> Creates feedback with message for given user
```json
REQUEST:
{
  "message": "Get schwifty !",
  "authorUsername": "postman"
}
RESPONSE
{
    "id": 2,
    "message": "Get schwifty !",
    "created": "2017-10-24T12:08:27.316Z",
    "authorUsername": "postman"
}
```

#### GET all feedback - /fms/feedback
> Returns all feedback objects.
```json
RESPONSE
[
    {
        "id": 2,
        "message": "Get schwifty !",
        "created": "2017-10-24T12:08:27.316Z",
        "authorUsername": "postman"
    },
    {
        "id": 50001,
        "message": "It was fine",
        "created": "2017-10-19T17:31:38.552Z",
        "authorUsername": "jozko123"
    },
]
```
#### GET filtered - /fms/feedback/filter?username=postman
> Returns list of feedback objects for given author.

Request parameter - username - username of author to filter feedback for.
```json
RESPONSE
[
    {
        "id": 4,
        "message": "It was fine ",
        "created": "2017-10-24T09:22:00.819Z",
        "authorUsername": "postman"
    },
    {
        "id": 5,
        "message": "get schwifty",
        "created": "2017-10-24T09:23:06.959Z",
        "authorUsername": "postman"
    }
]
```