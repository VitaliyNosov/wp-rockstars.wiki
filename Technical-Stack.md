# Technical Stack Overview

The Rock Stars theme is built with a focus on modularity, performance, and a premium "Headless-ready" architecture.

## 🔙 Backend (WordPress)

*   **Core**: WordPress 6.x.
*   **Custom Fields**: **Carbon Fields** (used for theme options and complex page metadata).
*   **API**: 
    *   **WPGraphQL**: Primary API for the Headless React app.
    *   **WordPress REST API**: Used for legacy widgets and internal AJAX handlers.
*   **External Integrations**:
    *   **Telegram Bot API**: Real-time notifications and administrative replies.
    *   **IP-API**: Geolocation resolution for leads.

## 🎨 Frontend (Theme)

*   **CSS**: **Tailwind CSS** (utility-first styling) with specialized modifications in `common/css/`.
*   **UI Components**: **Preline UI** (navigation, accordions, tabs).
*   **Animations**: **GSAP (TweenMax)** and Custom CSS Keyframes.
*   **Media**: 
    *   **Plyr.js**: Modern HTML5 video/audio player.
    *   **WaveSurfer.js**: Audio waveform visualizer.
*   **Lightbox**: **GLightbox** for image and video galleries.

## ⚛️ Frontend (React/Next.js)

*   **Framework**: **Next.js** 14.
*   **GraphQL Client**: **Apollo Client** for data fetching and state management.
*   **State Management**: React Hooks and SessionStorage for chat persistence.
*   **Styling**: Shared Tailwind CSS configurations.

## 🛠 Development & Deployment

*   **Tunnelling**: **Ngrok** (essential for local HTTPS/Telegram Webhook development).
*   **Documentation**: Markdown files managed via Git Wiki.
*   **Analytics**: Built-in Lead Statistics with Chart.js and Google Charts integration.
