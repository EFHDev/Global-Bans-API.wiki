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

<details>
<summary><strong>Example (JavaScript using Axios)</strong></summary>

```javascript
const axios = require('axios');

const getPlayerBanStatus = async (player) => {
  try {
    const response = await axios.get(`http://50.29.181.70:25565/api/user/check?player=${player}`);
    return response.data.status;
  } catch (error) {
    console.error('An error occurred:', error.message);
  }
};

if (getPlayerBanStatus('johndoe')) {
  console.log('User is banned');
  // Do something with this logic
}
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

public class CheckUserExample {
    public static void main(String[] args) {
        String apiUrl = "http://50.29.181.70:25565/api/user/check?player=johndoe";

        try {
            URL url = new URL(apiUrl);
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("GET");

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
            System.out.println("An error occurred: " + e.getMessage());
        }
    }
}
```

</details>

### Error Responses

- `404 Not Found`: If the user is not found or is not banned.
- `500 Internal Server Error`: If an error occurs on the server.

### Notes
* This ``ENDPOINT`` does not require auth and is available to everyone! 