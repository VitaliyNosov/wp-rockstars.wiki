# Installation & Local Setup

To develop and test the chat system locally, follow these steps.

## 1. Prerequisites
*   WordPress installed locally (e.g., LocalWP, XAMPP).
*   **Ngrok** or similar for HTTPS tunneling.
*   Telegram account and a bot created via `@BotFather`.

## 2. Setting up the Tunnel
Because Telegram requires HTTPS for webhooks, you must use a tunnel:
```bash
ngrok http 8081
```
Copy the `https://...` address provided by Ngrok.

## 3. WordPress Configuration
1.  Go to **WP Admin -> Theme Options -> Chat Settings**.
2.  Enter your **Telegram Bot Token**.
3.  Enter your **Telegram Chat ID** (Admin ID).
4.  Ensure the **Online Status** is set to "Yes".

## 4. Registering the Webhook
Open your browser and navigate to the following URL (replace with your data):
`https://api.telegram.org/bot<YOUR_TOKEN>/setWebhook?url=<YOUR_NGROK_URL>/wp-json/qa/v1/webhook`

## 5. Running the React App
1.  Navigate to the `rock-star` folder.
2.  Install dependencies: `npm install`.
3.  Start the server: `npm run dev`.
4.  The app will be available at `http://localhost:3000`.

---
*Tip: Ensure your `Access-Control-Allow-Origin` headers are set in `functions.php` to allow local development.*
