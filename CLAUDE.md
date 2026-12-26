# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Layout

The app lives in `StockyApp/`, not the repository root. Run all npm commands from there.

## Commands

```sh
cd StockyApp
npm install
npm run dev       # Vite dev server with hot reload
npm run build     # production build to dist/
npm run preview   # serve the production build locally
```

Node `^22.18.0 || >=24.12.0` is required. No test runner, linter, or formatter is configured.

## Architecture

Vue 3 single-page app built with Vite, in plain JavaScript (no TypeScript). It is currently the unmodified `create-vue` starter: the components in `src/components/` are template placeholders, and there is no router, state store, or backend/API layer yet.

- `index.html` loads `src/main.js`, which imports the global CSS and mounts `App.vue` on `#app`.
- Components use `<script setup>` single-file components with scoped styles.
- `@` is an alias for `src/`. It is defined in both `vite.config.js` (for bundling) and `jsconfig.json` (for the editor), so change them together.
- `src/assets/base.css` defines the color palette and semantic CSS variables (`--color-*`), including dark mode overrides. Use the semantic variables in components rather than the raw `--vt-c-*` palette.
- `src/assets/main.css` imports `base.css` and carries starter layout rules: at 1024px and wider, `#app` becomes a two-column grid and `body` a centered flex container. These affect every page, so expect to revise them when replacing the starter layout.
