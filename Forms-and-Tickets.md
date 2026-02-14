# Forms, Tickets & Statistics

The theme includes a comprehensive feedback and lead tracking system called the "Ticket System".

## 🛠 Integrated Components

### 1. Contact Form
Standard contact requests go through `wp_custom_handle_ticket_submission`. 
*   **Logic**: Captures Name, Email, and Message.
*   **Enrichment**: Automatically detects **UTM Source**, Medium, and Campaign.
*   **Geolocation**: Resolves visitor's Country and City using the IP-API service.

### 2. Subscription System
A specialized form for newsletter signups (`wp_custom_handle_subscribe_submission`).
*   **Unified Tracking**: Subscriptions are also saved as `ticket` posts with a `subscription` type flag, allowing them to appear in the same admin dashboard as contact requests.

### 3. Ticket Dashboard
All leads are managed in the **Tickets** menu in WP Admin.
*   **Custom View**: Enhanced admin columns for quick message preview.
*   **Rich Details**: A specialized meta box showing formatted lead info and geolocation details.

## 📊 Analytics & Export

### Statistics Page
Located under **Tickets -> Statistics**, this page provides:
*   **Trends**: Visual charts (Chart.js) showing lead volume over 7 days, 1 month, or 1 year.
*   **Map**: A Google GeoChart showing where your leads are coming from globally.
*   **Demo Data**: Tools to generate or clear demo data for testing.

### CSV Export
Administrators can export the entire lead database to a CSV file for use in CRM systems or Excel. The export includes all metadata, including UTMs.
