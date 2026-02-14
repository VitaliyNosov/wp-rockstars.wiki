# System Architecture

The chat system is built as a bridge between three main components:
1.  **WordPress Backend**: Acts as the central hub for data storage and logic.
2.  **Telegram Bot**: Used by administrators to receive and reply to messages.
3.  **Frontend (Widget/React)**: The user interface where visitors send messages.

## 🔄 Message Flow

### 1. User sends a message
*   The visitor sends a message via the **Chat Widget** (JS) or **React App**.
*   The data is sent to WordPress via **REST API** (`/wp-json/qa/v1/contact`) or **GraphQL** (`sendChatMessage` mutation).
*   WordPress creates a `ticket` post and stores the message in the `_chat_history` meta field.

### 2. Notification to Administrator
*   WordPress sends a notification to the **Telegram Bot API**.
*   The message includes an "Inline Keyboard" with a "Reply" button.

### 3. Administrator replies
*   The admin clicks "Reply" in Telegram and sends a text or file.
*   Telegram sends a webhook to WordPress (`/wp-json/qa/v1/webhook`).
*   WordPress identifies the `ticket` by ID and appends the admin's reply to the message history.

### 4. User receives the reply
*   The Frontend (Widget/React) polls the WordPress server via REST/GraphQL.
*   New messages are fetched and displayed to the user in real-time.

## 🛠 Tech Stack
*   **PHP/WordPress**: Logic and Data storage.
*   **Carbon Fields**: Theme settings and metadata UI.
*   **WPGraphQL**: API layer for the Headless React app.
*   **Telegram Bot API**: Communication with admins.
