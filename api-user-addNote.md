# Add Note API

This API endpoint allows authorized admins to add a note to a user.

## Request

- Method: POST
- Path: `50.29.181.70:25565/api/user/addNote`
- Headers:
  - `Authorization`: Access token for authentication

### Request Body

The request body should be a JSON object with the following properties:

- `uuid` (string, required): The UUID of the user.
- `Admin` (string, required): The ID of the admin adding the note.
- `issuedDate` (string): The date the note is issued (optional).
- `noteContent` (string, required): The content of the note.

## Response

The API will respond with JSON containing the following properties:

- `success` (boolean): Indicates whether the note was added successfully.
- `message` (string): A descriptive message regarding the result of the operation.

## Authorization

This API endpoint requires admin-level authentication. The access token should be provided in the `Authorization` header of the request.

## Example

### Request

```http
POST /api/user/addNote HTTP/1.1
Host: example.com
Authorization: <API-Key>

{
  "uuid": "user-uuid",
  "Admin": "admin-id",
  "issuedDate": "2023-06-27",
  "noteContent": "This is a note for the user."
}
```

```js
const axios = require('axios');

const addNote = async (accessToken, uuid, adminId, issuedDate, noteContent) => {
  try {
    const response = await axios.post(
      '50.29.181.70:25565/api/user/addNote',
      {
        uuid: uuid,
        Admin: adminId,
        issuedDate: issuedDate,
        noteContent: noteContent
      },
      {
        headers: {
          Authorization: accessToken
        }
      }
    );
    return response.data;
  } catch (error) {
    console.error('An error occurred:', error.message);
  }
};

// Usage example
const accessToken = '<API Key>';
const uuid = 'user-uuid';
const adminId = 'admin-id';
const issuedDate = 'Date.Now()';
const noteContent = 'This is a note for the user.';

addNote(accessToken, uuid, adminId, issuedDate, noteContent)
  .then(result => {
    console.log('API response:', result);
  })
  .catch(error => {
    console.error('Error:', error);
  });

```

### Response

```json
{
  "success": true,
  "message": "Note added successfully."
}
```

In case of an error, the response will contain the appropriate error message with the `success` property set to `false`.
