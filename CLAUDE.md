# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Start Development Server
```bash
npm run dev
```
Starts the Vite development server on `http://localhost:5173`

### Build for Production
```bash
npm run build
```
Builds the application for production using Vite

### Preview Production Build
```bash
npm run preview
```
Serves the production build locally on `http://localhost:4173`

### Linting
```bash
npm run lint
```
Runs both Oxlint and ESLint with auto-fix enabled. The linting pipeline runs:
1. `oxlint . --fix -D correctness --ignore-path .gitignore`
2. `eslint . --fix`

### End-to-End Testing
```bash
# Install browsers for first run
npx playwright install

# Run all e2e tests
npm run test:e2e

# Run tests on specific browser
npm run test:e2e -- --project=chromium

# Run specific test file
npm run test:e2e -- tests/example.spec.ts

# Run tests in debug mode
npm run test:e2e -- --debug
```

## Architecture

This is a Vue 3 application built with:
- **Vue 3.5.18** with Composition API
- **Vite** as the build tool (using rolldown-vite for faster builds)
- **Pinia 3.0.3** for state management
- **Vue Router 4.5.1** for routing
- **Playwright** for end-to-end testing

### Project Structure
```
src/
├── components/     # Reusable Vue components
├── views/          # Page-level components
├── router/         # Vue Router configuration
├── stores/         # Pinia stores
├── assets/         # Static assets
├── App.vue         # Root component
└── main.js         # Application entry point
```

### Key Configuration Files
- `vite.config.js` - Vite build configuration with Vue plugin and devtools
- `eslint.config.js` - ESLint configuration with Vue, Playwright, and Oxlint plugins
- `playwright.config.js` - E2E testing configuration for Chrome, Firefox, and Safari
- `jsconfig.json` - JavaScript project configuration with path alias `@` → `src/`

### Node.js Requirements
- Node.js `^20.19.0` or `>=22.12.0` (specified in package.json engines)

### Development Features
- **Hot Module Replacement** via Vite
- **Vue DevTools** integration in development
- **Path aliasing**: Use `@/` to reference the `src/` directory
- **Dual linting**: Oxlint for performance + ESLint for comprehensive rules
- **Playwright testing**: Configured for cross-browser testing with local dev server integration

### Testing Strategy
- **E2E tests**: Located in `e2e/` directory using Playwright
- **Test configuration**: Automatically starts dev server (`npm run dev`) for local testing and preview server (`npm run preview`) for CI
- **Browser coverage**: Chromium, Firefox, and WebKit
- **CI optimization**: Headless mode, reduced parallelism, and retry logic for CI environments