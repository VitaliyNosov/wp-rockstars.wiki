# Quiz Module

The Quiz Module is an advanced multi-step form system that allows visitors to answer questions, upload files, and receive personalized notifications.

## ⚙️ Core Logic

The module consists of several parts:
1.  **Admin Settings**: Managed via Theme Options using Carbon Fields (`quiz-settings.php`).
2.  **Modal UI**: A native WordPress modal (`quiz-modal.php`) for the visitor.
3.  **Submission Engine**: Handles entry into the database (`quiz-submissions.php`).

## 📥 Submission Process

When a user submits a quiz:
*   **Database**: A new `quiz_submission` post is created.
*   **Meta Mapping**: All fields are dynamically saved using the `_quiz_[field_name]` pattern.
*   **File Handling**: Supports standard PHP uploads and Base64 (GraphQL sideloading).
*   **Notifications**:
    *   **Email**: Sends a full HTML report to the configured admin email.
    *   **Telegram**: Sends a structured report to the Telegram Bot including files (via CURLFile).

## 📡 GraphQL Integration

The quiz data is exposed via GraphQL to support the Headless app:
*   **Query**: `getQuiz` (fetches structure and settings).
*   **Mutation**: `submitQuiz` (handles data and Base64 files).

## 🔑 Key Features
*   **Dynamic Structure**: Quiz steps and fields are customizable via the WP admin.
*   **Auto-Detection**: The system tries to identify user names/emails even if not explicitly labeled.
*   **Rich Reporting**: Includes IP address and submission timestamps.
