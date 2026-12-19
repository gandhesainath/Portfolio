# Gandhe Sainath — Portfolio

A responsive, frontend-only personal portfolio built with React, Vite, JavaScript and CSS.

## Run locally

Requirements: Node.js 18 or newer and npm.

```sh
npm install
npm run dev
```

Vite prints the local development URL (usually `http://localhost:5173`). To create and preview the production build:

```sh
npm run build
npm run preview
```

## Project structure

- `src/main.jsx` — page sections, reusable React components, profile content and interactions.
- `src/styles.css` — design tokens, themes, responsive layouts and component styling.

Project details live in the `projectData` array in `src/main.jsx`. Tovin AI Chatbot links to its supplied GitHub repository and live deployment. The other project cards do not show repository placeholders because no URLs were supplied. Cards use CSS artwork until screenshots are available.

All resume buttons open the supplied resume link.

Theme preference is stored in `localStorage`. The project filter and copy email button run entirely in the browser. The copy action requires a secure browser context (HTTPS or localhost).
