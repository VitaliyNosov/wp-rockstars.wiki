# GraphQL API Documentation

The project uses **WPGraphQL** to expose chat functionality to the Headless React frontend.

## 🔍 Queries

### 1. `chatStatus`
Checks if the chat is currently online.
```graphql
query GetChatStatus {
  chatStatus {
    isOnline
    offlineMsg
  }
}
```

### 2. `chatHistory`
Retrieves the message history for a specific session.
```graphql
query GetChatHistory($sessionId: String!) {
  chatHistory(sessionId: $sessionId) {
    sessionId
    messages {
      id
      role
      text
      attachmentUrl
      isVoice
      isVideo
      timestamp
    }
  }
}
```

## ✍️ Mutations

### 1. `sendChatMessage`
Sends a message or file to the administrator.
```graphql
mutation SendMessage($input: SendChatMessageInput!) {
  sendChatMessage(input: $input) {
    success
    message
    sentMessage {
      text
      attachmentUrl
    }
  }
}
```
**Input Fields:**
*   `sessionId`: (String) Unique session ID.
*   `name`: (String) Visitor name.
*   `email`: (String) Visitor email.
*   `message`: (String) Text message.
*   `fileBase64`: (String) Base64 encoded file content.
*   `fileName`: (String) Name of the file with extension.
*   `isVoice`: (Boolean) True if audio recording.
*   `isVideo`: (Boolean) True if video recording.
*   `duration`: (Int) Duration in seconds for media files.

---
*Note: All attachment URLs are automatically resolved for Ngrok/Proxy compatibility.*
