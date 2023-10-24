# Nearby events API Documentation

## Introduction

Welcome to the Task Manager API documentation. This API allows you to create, read, update, and delete tasks. It is designed to help you manage your to-do list efficiently.

## Base URL

The base URL for this API is **https://HOSTURL/functions/eventsAround**.

## Authentication

To use this API, you need to authenticate. We use API keys for authentication. Please contact the administrator to obtain your API key.

Include your API key in the request header as follows:

```
Content-Type: application/json
X-Parse-Application-Id: APPID
X-Parse-REST-API-Key: RESTID
X-Parse-Session-Token: USERTOKEN
```

## Endpoints

### 1. List all events

#### URL:
/classes/Event

#### Method:
GET

#### Description:
Get a list of all events.

#### Request:

Headers:
```
Content-Type: application/json
X-Parse-Application-Id: APPID
X-Parse-REST-API-Key: RESTID
X-Parse-Session-Token: USERTOKEN
```

#### Response:

Status Code: 200 (OK)
Body:
```
{
  "results": [
  {
  "name": "Picnic \ud83c\udf49",
  "createdAt": "2019-08-20T19:28:00.922Z",
  "updatedAt": "2019-08-20T19:35:48.615Z",
  "createdBy": {
    "name": "Restie",
    "username": "restie",
    "createdAt": "2019-06-14T16:43:55.834Z",
    "updatedAt": "2022-11-15T20:16:15.155Z",
    "picture": {
      "__type": "File",
      "name": "e250860f0bd05edd0c226b3d6467cbc8_profile.jpeg",
      "url": "https:\/\/parsefiles.back4app.com\/6UcvC2yYalNccIUzGa067RYWhCPeD4prd5pXsFWG\/e250860f0bd05edd0c226b3d6467cbc8_profile.jpeg"
    },
    "settings": {
      "__type": "Pointer",
      "className": "Settings",
      "objectId": "EUp5fapP0m"
    },
    "email": "info@letsechoapp.com",
    "isBanned": false,
    "bio": "I\u2019m the main user. \u270c\ufe0f",
    "ACL": {
      "*": {
        "read": true
      },
      "gr0Z0VPYGe": {
        "read": true,
        "write": true
      }
    },
    "objectId": "gr0Z0VPYGe",
    "__type": "Object",
    "className": "_User"
  },
  "startDate": {
    "__type": "Date",
    "iso": "2019-09-19T18:00:00.000Z"
  },
  "endDate": {
    "__type": "Date",
    "iso": "2019-09-19T22:00:00.000Z"
  },
  "isAvailable": true,
  "banner": {
    "__type": "File",
    "name": "5f9ace3f779d4da3244058619fb4eb80_5e79d483906207.5d4adb54440f8.jpg",
    "url": "https:\/\/parsefiles.back4app.com\/6UcvC2yYalNccIUzGa067RYWhCPeD4prd5pXsFWG\/5f9ace3f779d4da3244058619fb4eb80_5e79d483906207.5d4adb54440f8.jpg"
  },
  "description": "Let's eat apples and sandwiches. \n\nBring your beers please \u270c\ufe0f",
  "requestStatus": "ACCEPTED",
  "whenIsHappening": "ENDED",
  "objectId": "PZAtWTNzes"
}
]
}
```

### 2. Create a new event

#### URL:
/classes/Event

#### Method:
POST

#### Description:
Create a new event.

#### Request:

Headers:
```
Content-Type: application/json
X-Parse-Application-Id: APPID
X-Parse-REST-API-Key: RESTID
X-Parse-Session-Token: USERTOKEN
```

Body:
```
{
  "place": {
    "__type": "Pointer",
    "className": "Place",
    "objectId": "a6FHSBnd1Q"
  },
  "startDate": {
    "__type": "Date",
    "iso": "2021-11-14T17:42:10.444+0100"
  },
  "name": "Paw",
  "description": "Description",
  "banner": null
}
```

#### Response:

Status Code: 201 (Created)
Body:

```
{
  "objectid": 3,
  "createdAt":  {
    "__type": "Date",
    "iso": "2021-11-14T17:42:10.444+0100"
  }
}
```

### 3. Get a event by ID
URL: /tasks/{task_id}
Method: GET
Description: Get a task by its ID.
Request:

Headers:
Authorization: Bearer YOUR_API_KEY
Response:

Status Code: 200 (OK)
Body:
json
Copy code
{
  "id": 1,
  "title": "Complete project report",
  "completed": false
}
4. Update a task
URL: /tasks/{task_id}
Method: PUT
Description: Update an existing task.
Request:

Headers:
Authorization: Bearer YOUR_API_KEY
Body:
json
Copy code
{
  "title": "Complete project report",
  "completed": true
}
Response:

Status Code: 200 (OK)
Body:
json
Copy code
{
  "id": 1,
  "title": "Complete project report",
  "completed": true
}

### 5. Delete a task
URL: /tasks/{task_id}
Method: DELETE
Description: Delete a task by its ID.
Request:

Headers:
Authorization: Bearer YOUR_API_KEY
Response:

Status Code: 204 (No Content)
Error Handling

The API returns appropriate status codes and error messages for common issues. Please refer to the [Error Handling](https://chat.openai.com/#error-handling) section for more details.

Error Handling

400 (Bad Request): Invalid request or request data.
Response Body:
json
Copy code
{
  "error": "Invalid request data"
}
401 (Unauthorized): Authentication failure.
Response Body:
json
Copy code
{
  "error": "Unauthorized. Please provide a valid API key."
}
404 (Not Found): Resource not found.
Response Body:
json
Copy code
{
  "error": "Task not found"
}
500 (Internal Server Error): Server encountered an error.
Response Body:
json
Copy code
{
  "error": "Internal Server Error"
}
Conclusion

Thank you for using the Task Manager API. If you have any questions or need further assistance, please contact our support team at [support@example.com](mailto:support@example.com).

This is a simplified example of a backend documentation for a basic API. In a real-world scenario, you would include more details, such as query parameters, rate limiting, and more comprehensive error handling.