## Add Note to User's Punishments

This endpoint allows you to add a note to a user's punishments. The note can provide additional information or context related to the user's infractions or actions.

### Request

- URL: `/api/user/addNote`
- Method: `POST`
- Authentication: Required (API Key)

#### Request Headers

- `Authorization`: API Key used for authentication.

#### Request Body

The request body should contain the following parameters:

- `player` (query parameter): The username of the user to whom the note should be added.
- `noteContent` (request body): The content of the note to be added.

### Response

- Success Response: 200 OK
  - Description: The note was successfully added to the user's punishments.
  - Content: A success message indicating that the note was added.

- Error Response: 404 Not Found
  - Description: The specified user or administrator was not found.
  - Content: A "Not Found" error message.

- Error Response: 500 Internal Server Error
  - Description: An error occurred while adding the note.
  - Content: An error message indicating the failure reason.

### Example

<details>
<summary><strong>Implementation (JavaScript using Axios)</strong></summary>

```javascript
const axios = require('axios');

export function addNotetoPlayer(player, noteContent) {
  const apiUrl = 'http://50.29.181.70:25565/api/user/addNote';
  const apiKey = 'YOUR_API_KEY'; // Replace with your actual API key

  const data = {
    noteContent: noteContent
  };

  const headers = {
    Authorization: apiKey
  };

  const params = {
    player: player
  };

  // Make the POST request
  axios.post(apiUrl, data, { headers, params })
    .then(response => {
      console.log('Note added:', response.data);
    })
    .catch(error => {
      console.error('Error adding note:', error.response.data);
      return "Error adding note: " + error;
    });
}
```

</details>

<details>
<summary><strong>Implementation (Java using HttpURLConnection)</strong></summary>

```java
import java.io.BufferedReader;
import java.io.DataOutputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;

public class AddNoteExample {
    public static void main(String[] args) {
        String apiUrl = "http://50.29.181.70:25565/api/user/addNote?player=JohnDoe";
        String apiKey = "YOUR_API_KEY"; // Replace with your actual API key
        String noteContent = "User was warned for violating community guidelines.";

        try {
            URL url = new URL(apiUrl);
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("POST");
            connection.setRequestProperty("Authorization", apiKey);
            connection.setRequestProperty("Content-Type", "application/json");

            String postData = "{\"noteContent\": \"" + noteContent + "\"}";

            connection.setDoOutput(true);
            DataOutputStream outputStream = new DataOutputStream(connection.getOutputStream());
            outputStream.writeBytes(postData);
            outputStream.flush();
            outputStream.close();

            int responseCode = connection.getResponseCode();
            System.out.println("Response Code: " + responseCode);

            BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
            String inputLine;
            StringBuilder response = new StringBuilder();

            while ((inputLine = in.readLine()) != null) {
                response.append(inputLine);
            }
            in.close();

            System.out.println("Note added: " + response.toString());
        } catch (IOException e) {
            e.printStackTrace();
            System.out.println("Error adding note:

 " + e.getMessage());
        }
    }
}
```

</details>

### Notes

- Make sure to replace `YOUR_API_KEY` in the request header with the actual API key for authentication.
- The `player` query parameter should contain the username of the user to whom the note will be added.
- The `noteContent` parameter in the request body should contain the content of the note to be added.
- If the specified user or administrator is not found, a "Not Found" error will be returned.
- Upon successful addition of the note, a 200 OK response with the message "Note added" will be returned.
- In case of an error during note addition, a 500 Internal Server Error response will be returned with an appropriate error message.