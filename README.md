# Responsive Amazon Clone

A responsive e-commerce storefront UI replicating Amazon's core homepage experience, built using **HTML5**, **CSS3**, and **Vanilla JavaScript**. Designed with zero external frameworks, the project features a multi-tier navigation bar, an interactive hero image carousel, structured category grid cards, and horizontal product sliders.

## Key Features

- **Amazon-Style Navigation & Sub-Header:** Includes brand logo, delivery location selector, category search bar, language indicator, account menu, and shopping cart icon.
- **Interactive Hero Banner Slider (`script.js`):** JavaScript-driven image carousel cycling through promotional header banners (`header1.jpg` – `header6.jpg`) with navigation controls.
- **Multi-Column Category Grid Cards:** Responsive 4-card category showcase rows (`box1`, `box2`, `box3`) styled using CSS Flexbox/Grid.
- **Horizontal Product Carousels:** Scrollable product deal strips (`product1` and `product2` collections) complete with product thumbnails, ratings, and promotional banners.
- **Responsive Design & Zero Dependencies:** Adapts smoothly across desktop, tablet, and mobile viewports using pure HTML, CSS, and ES6+ JavaScript.

## Tech Stack

- **Markup:** HTML5
- **Styling & Layout:** CSS3 (Flexbox, CSS Grid, Media Queries)
- **Interactivity:** Vanilla JavaScript (ES6+ DOM Manipulation)

## Project Structure

```text
Responsive-Amazon-Clone/
├── assets/
│   ├── amazon_logo.png / amazon_logo_dark.png   # Brand logos & UI icons
│   ├── header1.jpg .. header6.jpg               # Hero carousel banner images
│   ├── box1-1.jpg .. box3-4.jpg                 # Category card grid thumbnails
│   ├── product1-1.jpg .. product2-12.jpg        # Horizontal product slider items
│   └── cart_icon.png, search_icon.png, etc.     # Navigation & rating icons
├── index.html                                   # Main storefront layout
├── style.css                                    # Responsive grid, navbar & card styling
├── script.js                                    # Hero slider & horizontal scroll logic
└── README.md                                    # Project documentation
