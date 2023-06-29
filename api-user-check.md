
## Check User 

The Check User Route allows you to check if a user is banned or not based on their username.

### Endpoint

```
GET /api/user/check?player={player}
```
Please note, this route has no authentication. 

### Parameters

| Parameter | Type   | Description                 |
| --------- | ------ | --------------------------- |
| player    | string | The username of the player. |

### Response

The API responds with the following JSON object:

```json
{
  "status": boolean,
  "reason": string,
  "expires": string
}
```

- `status`: Indicates whether the player is banned (`true`) or not (`false`).
- `reason`: The reason for the ban (if the player is banned).
- `expires`: The expiration date of the ban (if the player is banned).

### Example

#### Request

```
GET http://50.29.181.70:25565/api/user/check?player=KestrelTrap
```

#### Response

```json
{
  "status": true,
  "reason": "Inappropriate behavior",
  "expires": "2023-07-15"
}
```

### Error Responses

- `404 Not Found`: If the user is not found or is not banned.
- `500 Internal Server Error`: If an error occurs on the server.

## Usage

To use the Check User API, make an HTTP GET request to the endpoint with the `player` parameter set to the desired username. The API will respond with the ban status, reason, and expiration date (if applicable) for the specified player.

Here's an example using axios:

```js
const axios = require('axios');

const getPlayerBanStatus = async (player) => {
  try {
    const response = await axios.get(`http://50.29.181.70:25565/api/user/check?player=${player}`);
    return response.data.status;
  } catch (error) {
    console.error('An error occurred:', error.message);
  }
};

if (getPlayerBanStatus('johndoe');) {
console.log("User is banned")
//Do something with this logic
}
