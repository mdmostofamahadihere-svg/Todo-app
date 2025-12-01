# Modern Todo App

A production-ready Todo App built with React, Tailwind CSS, and LocalStorage.

## Features

- ✨ Modern Glassmorphism UI
- 🌓 Dark/Light Mode
- 📝 Add, Edit, Delete Todos
- ✅ Mark as Complete/Incomplete
- 🔍 Filter by All/Active/Completed
- 💾 LocalStorage Persistence
- 📱 Fully Responsive
- 🎨 Cyan/Teal Color Scheme

## Tech Stack

- React (Vite)
- Tailwind CSS
- LocalStorage API

## File Structure

```
Todo App/
├── src/
│   ├── components/
│   │   └── TodoItem.jsx
│   ├── hooks/
│   │   └── useLocalStorage.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── tailwind.config.js
├── postcss.config.js
└── package.json
```

## Installation

1.  Clone the repository or navigate to the project folder:
    ```bash
    cd "Todo App"
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Start the development server:
    ```bash
    npm run dev
    ```

## Deployment to Vercel

1.  Install Vercel CLI (optional) or use the web dashboard.
2.  Run `npm run build` to create a production build.
3.  Deploy using Vercel:
    -   Push your code to GitHub.
    -   Go to [Vercel](https://vercel.com) and import your repository.
    -   The default settings for Vite (Framework Preset: Vite) should work automatically.
    -   Click **Deploy**.

Alternatively, using Vercel CLI:
```bash
npx vercel
```
