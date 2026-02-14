# Landing Page System

The Rock Stars theme is designed to build high-converting landing pages quickly using a modular block system.

## 🏗 Modular Construction

Landing pages are powered by **Carbon Fields** and use the `landings-template.php`. Each page is built using several tabs in the admin panel:

### Content Blocks:
1.  **Hero Section**: customizable titles, descriptions, and ratings.
2.  **Content Builder (Complex)**: Allows adding Paragraphs, Headings, Quotes, and Images in any order.
3.  **Features (Tabs)**: A tabbed interface to showcase main selling points.
4.  **Icon Blocks (Cards)**: Grid of cards with SVG icons.
5.  **FAQ**: Accordion-style questions and answers.
6.  **Pricing**: Modular pricing tables with monthly/annual toggles.
7.  **Dynamic Blog**: Selects and displays posts from a specific category.

## 🎨 UI & Frontend

The landing pages utilize modern lightweight libraries for a premium feel:
*   **Tailwind CSS**: Utility-first styling.
*   **Preline UI**: Accessible components like Accordions and Tabs.
*   **GSAP (TweenMax)**: Smooth animations (e.g., logo bursts).
*   **GLightbox**: Modern responsive lightboxes for images/video.
*   **Plyr / WaveSurfer**: Premium media players for audio and video sections.

## 📡 GraphQL Exposure

Every landing page block is mapped to a GraphQL field in `inc/graphql-register.php`. This allows the React app to fetch the exact same content and layout as the native WP theme.
