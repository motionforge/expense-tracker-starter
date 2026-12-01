# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project context

Starter project for a Claude Code course: a React 19 + Vite 7 expense tracker that **intentionally** ships with a bug, poor UI, and messy code, to be fixed step by step. Don't treat these as accidents to silently clean up beyond what the current task asks for.

## Commands

```bash
npm install
npm run dev      # Vite dev server at http://localhost:5173
npm run build    # production build to dist/
npm run preview  # serve the built dist/
npm run lint     # ESLint (flat config in eslint.config.js)
```

There is no test runner configured yet.

## Architecture

Plain JavaScript (JSX, no TypeScript), no router, no state library, no persistence.

- [src/main.jsx](src/main.jsx) mounts `<App />` in `StrictMode`.
- [src/App.jsx](src/App.jsx) owns the `transactions` array (seed data in `useState`) and the shared `categories` list, and passes them down. Nothing is saved; a reload resets to the seed data.
- [src/Summary.jsx](src/Summary.jsx) computes and shows the income, expense and balance totals from `transactions`.
- [src/TransactionForm.jsx](src/TransactionForm.jsx) holds its own input state and passes each new transaction up through `onAdd`.
- [src/TransactionList.jsx](src/TransactionList.jsx) holds its own type and category filter state and renders the filtered table. Each row's Delete button asks for confirmation with `window.confirm`, then calls `onDelete(id)`.
- Styling is plain CSS: [src/App.css](src/App.css) for the app, [src/index.css](src/index.css) for globals.

Transaction shape: `{ id, description, amount, type: "income" | "expense", category, date: "YYYY-MM-DD" }`. Categories are a hardcoded array in `App.jsx` shared by the form and the filter dropdown.

`amount` is stored as a **number**. Form input arrives as a string and is converted with `parseFloat` in `handleSubmit`. Keep it numeric, or the `reduce` totals will join strings instead of adding.

## Lint notes

`no-unused-vars` ignores identifiers matching `^[A-Z_]`. `eslint-plugin-react-refresh` (vite preset) warns when a component file also exports non-components.
