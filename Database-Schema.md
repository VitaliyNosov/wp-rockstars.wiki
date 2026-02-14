# Database & Metadata Schema

The system uses WordPress Custom Post Types and Meta Fields to manage chat data.

## 📂 Custom Post Types

### 1. `qa` (Q&A / Knowledge Base)
*   **Purpose**: Stores "Offline" answers for the bot.
*   **GraphQL Name**: `qaItem`.
*   **Fields**: `title` (Question), `content` (Answer).

### 2. `ticket` (Chat Sessions)
*   **Purpose**: Stores a full history of a visitor's conversation.
*   **Fields**: `title` (Session ID + Name), `content` (Text log of the chat).

## 🔑 Metadata Reference (`ticket` post type)

| Meta Key | Type | Description |
| :--- | :--- | :--- |
| `_chat_session_id` | String | Unique ID stored in browser sessionStorage. |
| `_chat_history` | Array | Serialized array of all messages (role, text, time, flags). |
| `_wp_custom_sender_name` | String | Name provided by the user (or 'Visitor'). |
| `_wp_custom_sender_email` | String | Email provided by the user. |
| `_tg_message_id` | String | Last message ID from Telegram (used for threading). |

## 🎨 Message History Structure
The `_chat_history` field stores an array of objects:
```json
{
  "role": "user | bot",
  "text": "Message content",
  "attachment": "URL to file",
  "is_voice": true,
  "is_video": false,
  "time": "YYYY-MM-DD HH:MM:SS"
}
```
