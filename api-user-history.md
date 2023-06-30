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

<details>
<summary><strong>Example (JavaScript using Axios)</strong></summary>

```javascript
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

</details>

<details>
<summary><strong>Example (Java using HttpURLConnection)</strong></summary>

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;

public class GetUserHistoryExample {
    public static void main(String[] args) {
        String apiUrl = "http://50.29.181.70:25565/api/user/history/?player=john_doe&type=all";
        String apiToken = "<YOUR_API_TOKEN>"; // Replace with your actual API token

        try {
            URL url = new URL(apiUrl);
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("GET");
            connection.setRequestProperty("Authorization", apiToken);

            int responseCode = connection.getResponseCode();
            System.out.println("Response Code: " + responseCode);

            BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
            String inputLine;
            StringBuilder response = new StringBuilder();

            while ((inputLine = in.readLine()) != null) {
                response.append(inputLine);
            }
            in.close();

            System.out.println("Response: " + response.toString());
        } catch (IOException e) {
            e.printStackTrace();
            System.out.println("An error occurred:

 " + e.getMessage());
        }
    }
}
```

</details>

## Error Responses

In case of an error, the API will respond with an appropriate HTTP status code and a corresponding error message in the response body.

- `404 Not Found`: The specified user was not found.
- `500 Internal Server Error`: An error occurred while retrieving the history.

Please handle these error responses accordingly in your application.