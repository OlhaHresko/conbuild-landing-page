# Conbuild — Construction Company Landing Page

A responsive landing page for a construction company, built with HTML, CSS, and Vanilla JavaScript.

![Conbuild website preview](./assets/img/readme-preview.png)

## About the Project

Conbuild is a multi-section landing page designed to showcase the services, projects, team, and expertise of a construction company.

The project is based on an original Figma design and was developed independently as a personal frontend portfolio project.

The original design was created for a charity HTML event for junior developers. Although I discovered the challenge after the event had ended, I decided to take on the task and develop my own implementation.

The original desktop-only design was extended with a fully responsive layout for mobile, tablet, and desktop screens.

## Features

- **Responsive Layout** - adapted for mobile, tablet, and desktop screen sizes.
- **Interactive Navigation** - responsive navigation menu, burger menu, social media dropdown, and active section highlighting.
- **Swiper Carousels** - interactive sliders for services, company information, and projects.
- **Dynamic Content Rendering** - services, projects, team members, and blog articles loaded from JSON files using the Fetch API.
- **Interactive Modals** - detailed views for services, projects, team members, and blog articles.
- **Modal Accessibility** - keyboard navigation, focus trapping, focus restoration, Escape key handling, and background scroll locking.
- **Animated Statistics** - counters triggered when entering the viewport using the Intersection Observer API.
- **YouTube Integration** - interactive video selection using the YouTube IFrame Player API.
- **Interactive Testimonials** - switching between customer reviews and profile information.
- **Multi-step Pricing Form** - plan selection, form validation, and interactive confirmation screens.
- **Blog Section** - dynamically rendered articles with a load-more feature and detailed article modals.
- **Interactive UI Elements** - hover effects, transitions, and micro-interactions.

## Technologies Used

- **HTML5** - semantic markup and page structure.
- **CSS3** - responsive layouts, Flexbox, media queries, CSS custom properties, and fluid typography.
- **JavaScript (ES6+)** - DOM manipulation, event handling, dynamic content rendering, and interactive functionality.
- **Swiper.js 11** - touch-enabled carousels and sliders.
- **YouTube IFrame Player API** - embedded video playback and controls.
- **JSON** - structured content storage.
- **Google Fonts** - Barlow, Jost, and DM Sans.

## Technical Highlights

### Responsive Design

The original Figma design was desktop-only. The responsive layout was developed independently, using CSS media queries and flexible sizing techniques to accommodate different screen sizes.

### Dynamic Content Rendering

Content for services, projects, team members, and blog articles is stored in separate JSON files and loaded dynamically using the Fetch API.

### Modal Management

Custom modal functionality includes:

- Focus trapping and keyboard navigation.
- Focus restoration after closing a modal.
- Closing modals with the Escape key.
- Closing modals by clicking the backdrop.
- Background scroll locking.
- Form and UI state resetting when modals are closed.

### Reusable SVG Icons

SVG sprite implementation allows icons to be reused throughout the interface without duplicating SVG markup.

### Fluid Typography

CSS clamp() is used to create fluid font sizes that adapt smoothly to different viewport widths.

## Project Structure

```text
conbuild-landing-page/
├── assets/
│ ├── data/
│ │ ├── blog-posts.json
│ │ ├── projects.json
│ │ ├── services.json
│ │ └── team.json
│ ├── img/
│ │ ├── about/
│ │ ├── blog/
│ │ ├── projects/
│ │ ├── team/
│ │ └── testimonials/
│ └── sprite.svg
├── css/
│ └── styles.css
├── js/
│ └── main.js
├── favicon.ico
├── favicon.svg
├── index.html
├── prettierrc.json
└── README.md
```

## Getting Started

To run the project locally:

1. Clone the repository:

git clone https://github.com/OlhaHresko/conbuild-landing-page.git

2. Open the project folder in your code editor.

3. Start a local development server (for example, using the Live Server extension in Visual Studio Code).

4. Open the local URL provided by the development server in your browser.

No build tools or package installation are required.

## Limitations

This project focuses on frontend development. Forms demonstrate client-side interactions and validation only. No backend integration, actual data submission, or payment processing is implemented.

## Credits & Acknowledgements

The project is based on a Figma design shared by [Natalia Davydova](https://t.me/natti_jun_front) as part of a charity HTML event for junior developers.

The original challenge was to build a website using HTML, CSS, and JavaScript without frameworks.

I discovered the challenge after the event had ended and completed it independently as a personal portfolio project.

- [Original Figma design](https://www.figma.com/design/xQeRhxFMgHJ1aqcvFNNoyV/Conbuild_With_Out_Products?node-id=0-1&p=f)

- [Original challenge post](https://t.me/natti_jun_front/241)

## Author

**Olha Hresko**
