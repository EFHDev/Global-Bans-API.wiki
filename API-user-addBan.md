---

# API Route: Add Ban to User

This API route allows you to add a global ban to a user.

## Endpoint

```
POST /api/user/addBan
```

## Parameters

- `player` (query parameter): The username of the user to ban.

## Request Body

The request body should be a JSON object with the following properties:

- `reason` (string, required): The reason for the ban.
- `expires` (string, required): The expiration date of the ban (in format: `YYYY-MM-DD`).

## Authentication

This endpoint requires authentication using an API token. Include the API token in the `Authorization` header of the request as follows:

```
Authorization: <API_TOKEN>
```

Replace `<API_TOKEN>` with your actual API token. You must have explicet permission with a level of ``2`` to use this route. This is only handed out to developers making plugins such as Anti-Cheat.

## Response

The API will respond with the following status codes and response bodies:

- `200 OK`: The ban was successfully added. The response body will contain a message indicating the success.

- `400 Bad Request`: The specified Minecraft account doesn't exist.

- `403 Forbidden`: The admin attempting to add the ban does not have sufficient permission. The response body will contain an error message.

- `404 Not Found`: The user to ban was not found.

- `500 Internal Server Error`: An error occurred while adding the ban.

## Example

<details>
<summary><strong>Example (JavaScript using Axios)</strong></summary>

```javascript
import axios from 'axios';

const API_TOKEN = '<YOUR_API_TOKEN>';

const addBanToUser = async (player, reason, expires) => {
  try {
    const response = await axios.post('50.29.181.70:25565/api/user/addBan', {
      reason: reason,
      expires: expires
    }, {
      params: {
        player: player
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
const reason = 'Inappropriate behavior';
const expires = '2023-07-15';

addBanToUser(player, reason, expires);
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

public class AddBanToUserExample {
    public static void main(String[] args) {
        String apiUrl = "http://50.29.181.70:25565/api/user/addBan?player=john_doe";
        String apiToken = "<YOUR_API_TOKEN>"; // Replace with your actual API token

        try {
            URL url = new URL(apiUrl);
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("POST");
            connection.setRequestProperty("Authorization", apiToken);
            connection.setRequestProperty("Content-Type", "application/json");

            String requestBody = "{\"reason\":\"Inappropriate behavior\",\"expires\":\"2023-07-15\"}";
            connection.setDoOutput(true);
            connection.getOutputStream().write(requestBody.getBytes("UTF-8"));

            int responseCode = connection.getResponseCode();
            System.out.println("Response Code: " + responseCode);

            BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
            String inputLine;
            StringBuilder response = new StringBuilder();

            while ((inputLine = in.readLine()) != null) {
                response.append(inputLine);
            }
            in.close();

            System.out.println("

Response: " + response.toString());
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

- `400 Bad Request`: The specified Minecraft account doesn't exist.

- `403 Forbidden`: The admin attempting to add the ban does not have sufficient permission.

- `404 Not Found`: The user to ban was not found.

- `500 Internal Server Error`: An error occurred while adding the ban.

Please handle these error responses accordingly in your application.

---