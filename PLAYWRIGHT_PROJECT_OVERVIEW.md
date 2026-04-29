# Playwright TypeScript Project Overview

## Purpose
This repository is a Playwright + TypeScript test project configured for browser automation with the `@playwright/test` runner.

## Root Structure
- `package.json` - project metadata and devDependencies
- `playwright.config.ts` - Playwright test runner configuration
- `tests/` - primary test directory used by Playwright
- `tests-examples/` - example or demo test suite
- `playwright-report/` - generated HTML report output
- `test-results/` - saved test results from past runs

## package.json
- `name`: `playwright_demo`
- `version`: `1.0.0`
- `devDependencies`:
  - `@playwright/test` ^1.55.1
  - `@types/node` ^24.5.2
- Notes:
  - There are no `scripts` defined currently.
  - Run tests via `npx playwright test` after installing dependencies.

## Playwright configuration (`playwright.config.ts`)
Important settings:
- `testDir: './tests'`
- `fullyParallel: true`
- `forbidOnly: !!process.env.CI`
- `retries: process.env.CI ? 2 : 0`
- `workers: process.env.CI ? 1 : undefined`
- `reporter: 'html'`
- `use.headless: false`
- `use.trace: 'on-first-retry'`

Browser projects:
- `chromium` using `Desktop Chrome`
- `firefox` and `webkit` are present but currently commented out
- mobile and branded browser projects are also commented out

Optional sections in config are disabled/commented:
- dotenv environment loading
- `baseURL`
- `webServer`

## Test files and intent
### `tests/example.spec.ts`
- Simple smoke tests against `https://playwright.dev/`
- Verifies page title contains `Playwright`
- Clicks "Get started" and checks for the `Installation` heading
- Uses `test` + `expect` from `@playwright/test`

### `tests-examples/demo-todo-app.spec.ts`
- Comprehensive demo test suite for `https://demo.playwright.dev/todomvc`
- Uses `test.describe`, `test.beforeEach`, and `test.afterEach`
- Covers:
  - adding todo items
  - input clearing behavior
  - ordering/appending items
  - mark all complete / clear complete
  - edit behavior and cancel on Escape
  - counter display
  - routing/filtering
  - persistence across reloads
- Includes helper functions:
  - `createDefaultTodos(page)`
  - `checkNumberOfTodosInLocalStorage(page, expected)`
  - `checkNumberOfCompletedTodosInLocalStorage(page, expected)`
  - `checkTodosInLocalStorage(page, title)`

## Key patterns for Copilot scanning
- Test files use `*.spec.ts`
- Playwright API imports:
  - `import { test, expect } from '@playwright/test'`
  - `import { test, expect, type Page } from '@playwright/test'`
- Main runtime configuration in `playwright.config.ts`
- Example app under test in demo file is external web app, not local source

## Recommended future cleanup or enhancements
- Add `scripts` to `package.json` for standard workflows:
  - `test`: `playwright test`
  - `test:report`: `playwright show-report`
- Add `baseURL` if local application tests are added later
- Separate examples from primary tests if `tests-examples/` should remain as demos
- Add a typed helper module if more tests are added, to share page utilities across suites

## Quick commands
- Install dependencies: `npm install`
- Run tests: `npx playwright test`
- Run a specific file: `npx playwright test tests/example.spec.ts`
- Show HTML report: `npx playwright show-report`

## Notes for future scanning
- The repo currently contains only two test entry points: one minimal smoke test and one demo TodoMVC suite.
- The Playwright config is minimal and intentionally defaults to Chrome desktop.
- There is no application source code in this repo; tests target external websites.
