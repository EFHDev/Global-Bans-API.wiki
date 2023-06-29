# API Route: Retrieve User History

This API route allows you to retrieve the history of a user based on the provided query parameters.

## Endpoint

```
GET /api/user/history/
```

## Parameters

- `player` (query parameter): The username of the user whose history you want to retrieve.
- `type` (query parameter): The type of history to retrieve. Possible values are:
  - `all`: Retrieve all types of history (bans, warns, mutes).
  - `warns`: Retrieve only warns history.
  - `bans`: Retrieve only bans history.
  - `mutes`: Retrieve only mutes history.

## Authentication

This endpoint requires authentication using an API token. Include the API token in the `Authorization` header of the request as follows:

```
Authorization: <API_TOKEN>
```

Replace `<API_TOKEN>` with your actual API token.

## Response

The API will respond with the following status codes and response bodies:

- `200 OK`: The request was successful. The response body will contain an array of objects representing the user's history based on the specified type. The structure of the response body will vary depending on the type of history requested.

Example response for `type=all`:
```json
[
  {
    "Username": "john_doe",
    "UUID": "1234567890",
    "Punishments": {
      "Bans": [...],
      "Warns": [...],
      "Mutes": [...]
    }
  }
]
```

- `404 Not Found`: The specified user was not found.
- `500 Internal Server Error`: An error occurred while retrieving the history.

## Example

### Request

```
GET /api/user/history/?player=john_doe&type=all
```

### Response

```
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "Username": "john_doe",
    "UUID": "1234567890",
    "Punishments": {
      "Bans": [...],
      "Warns": [...],
      "Mutes": [...]
    }
  }
]
```

```js
import axios from 'axios';

const API_TOKEN = '<YOUR_API_TOKEN>';

const getPlayerHistory = async (player, type) => {
  try {
    const response = await axios.get('50.29.181.70:25565/api/user/history', {
      params: {
        player: player,
        type: type
      },
      headers: {
        'Authorization': ` ${API_TOKEN}`
      }
    });

    console.log(response.data);
    // Handle the response data

  } catch (error) {
    console.error(error);
    // Handle the error
  }
};

// Usage
const player = 'john_doe';
const type = 'all';

getPlayerHistory(player, type);

```

## Error Responses

In case of an error, the API will respond with an appropriate HTTP status code and a corresponding error message in the response body.

- `404 Not Found`: The specified user was not found.
- `500 Internal Server Error`: An error occurred while retrieving the history.

Please handle these error responses accordingly in your application.
