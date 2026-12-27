# Kamangu Ng'ona — Developer Portfolio

A personal developer portfolio website presenting Kamangu Ng'ona's background, technical skills, selected software projects, professional experience, and contact information.

**Live site:** https://kamathecoinmaker.github.io/KN/  
**Repository:** https://github.com/kamathecoinmaker/KN

## Project category

**Personal Portfolio Website — Frontend Web Development**

This repository contains a static, responsive portfolio website. It is not a backend service or a full-stack application. Its purpose is to introduce the developer, showcase selected work, communicate technical capabilities, and provide ways for recruiters, clients, and collaborators to make contact.

## Features

- **Profile and introduction:** Hero section with developer summary and links to contact and GitHub.
- **About section:** Education, professional background, and development approach.
- **Project showcase:** Cards for selected software projects, with technology tags, summaries, and repository/documentation links.
- **Experience:** Professional experience presented in a structured layout.
- **Technical skills:** Grouped skills covering programming languages, frontend, backend, and databases.
- **Contact:** Contact details and a form integrated with FormSubmit's AJAX endpoint.
- **Responsive navigation:** Mobile menu and section-based navigation.
- **Theme switcher:** Light and dark appearance modes.
- **Motion and interaction:** Scroll-based section reveals, back-to-top control, and animated hero details.
- **SEO and sharing metadata:** Page description, canonical URL, and Open Graph metadata.

## Technology stack

| Technology | Usage |
| --- | --- |
| HTML5 | Semantic page structure and content |
| CSS3 | Layout, responsive styling, themes, transitions, and animations |
| JavaScript | Navigation, theme switching, scroll interactions, and contact-form submission |
| Google Fonts (Inter) | Typography |
| Font Awesome | Interface and social icons |
| FormSubmit | Contact-form delivery |

The repository is primarily implemented with HTML, CSS, and vanilla JavaScript. It does not use a frontend framework or require a build step.

## Project structure

```text
KN/
├── index.html               # Portfolio page and content sections
├── style.css                # Responsive layout, visual styles, and themes
├── script.js                # Interactive behaviour and contact form
├── portfolio pic.png        # Profile image used in the hero section
├── Kamangu_Ngona_Resume.pdf # Downloadable CV
└── README.md                # Project documentation
```

## Run locally

No package installation or compilation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/kamathecoinmaker/KN.git
   ```

2. Open the project folder:

   ```bash
   cd KN
   ```

3. Open `index.html` in a browser.

For a local web-server preview, use the VS Code Live Server extension or run a simple static server from the project directory.

## Deployment

The portfolio is configured for GitHub Pages at:

https://kamathecoinmaker.github.io/KN/

Push changes to the `main` branch and ensure GitHub Pages is configured to deploy from the intended branch and folder in the repository settings.

## Customisation

- Update profile text, project cards, experience, skills, and contact details in `index.html`.
- Adjust colours, spacing, responsive breakpoints, and visual components in `style.css`.
- Modify navigation, theme behaviour, animations, and contact-form handling in `script.js`.
- Replace `portfolio pic.png` to change the hero profile image.
- Replace `Kamangu_Ngona_Resume.pdf` when publishing an updated CV.

The contact form currently submits through FormSubmit's AJAX endpoint. If you change the destination email address, update the form action in `index.html` and complete any verification required by the provider.

## Accessibility and responsive design

The site includes semantic sections, labelled interactive controls, responsive layouts, and a reduced-motion preference in its stylesheet. Continue testing keyboard navigation, contrast, form feedback, and layouts across mobile and desktop screen sizes when making changes.

## Featured project

[Ticketing Mesh — repository](https://github.com/kamathecoinmaker/ticketing-mesh) · [Project README and implementation notes](https://github.com/kamathecoinmaker/ticketing-mesh/blob/main/README.md#implementation-notes)

Ticketing Mesh is a **real-time ticketing and seat-reservation application**. Its documentation describes a React frontend, Spring Boot backend, JWT authentication, temporary seat holds, PostgreSQL, Redis, and WebSocket updates, together with implementation limitations to consider before production use.

## License

No license is currently specified in this repository. Unless the owner adds a license, reuse and redistribution should not be assumed to be permitted.

---

Maintained by [Kamangu Ng'ona](https://github.com/kamathecoinmaker).
