# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

StockyApp is currently the unmodified `create-vue` scaffold (Vue 3 + Vite, plain JavaScript — no TypeScript, router, store, linter, or test runner yet). The `HelloWorld`/`TheWelcome`/`WelcomeItem`/`icons` components are template boilerplate and can be replaced.

## Commands

- `npm install` — install dependencies (Node `^22.18.0 || >=24.12.0`)
- `npm run dev` — Vite dev server with HMR (includes Vue DevTools plugin)
- `npm run build` — production build to `dist/`
- `npm run preview` — serve the production build
- `npm run format` — Prettier over `src/` (no semicolons, single quotes, 100-char width)

There is no lint or test script configured.

## Architecture notes

- Entry: `index.html` → `src/main.js` (imports `assets/main.css`, mounts `App.vue` on `#app`).
- `@` is aliased to `src/` (in `vite.config.js`, mirrored in `jsconfig.json` for editor support).
- Vue is pinned to the **release candidate** (`"vue": "rc"`), and `package.json` `overrides` force every `@vue/*` package (including `compiler-vapor` / `runtime-vapor`) to `rc` too. Keep these in sync when adding Vue-ecosystem packages; APIs may differ from stable Vue 3 docs.
