# Project Rules & Architecture (Playwright + TypeScript)

## 1. Tech Stack & Project Structure
- **Language & Runtime:** TypeScript (^5.8.3), Node.js.
- **Test Framework:** Playwright Test (^1.53.0).
- **Runners & CLI Tools:** `tsx` (^4.20.0), custom CLI runner (`src/core/runner.ts`).
- **Reporters:** Playwright built-in list + HTML reporter (`target/playwright-report`), `allure-playwright` (^3.4.1) with `allure-commandline` (^2.34.1).
- **Directory Structure & Purpose:**
  - `src/api/`: API automation layer
    - `assertions/`: API response assertions (`api-assertions.ts`)
    - `clients/`: HTTP client wrapper (`api-client.ts`, `request-builder.ts`, `response-wrapper.ts`)
    - `models/`: TypeScript interfaces/models for requests/responses (`book.ts`, `books-response.ts`)
    - `services/`: API endpoint service wrappers (`book-store.service.ts`)
    - `steps/`: Reusable API business step wrappers (`book-store.steps.ts`)
  - `src/config/`: Configuration layer
    - `brands/`: Brand-specific configuration files (`demoqa.ts`)
    - `brand-registry.ts`, `runtime-options.ts`, `types.ts`: Brand registration, runtime parsing, and configuration interfaces
  - `src/core/`: Test framework core
    - `fixtures/`: Custom Playwright test and worker fixtures (`test-fixtures.ts`)
    - `runner.ts`: Custom programmatic CLI runner for brand/tag/type filtering
  - `src/shared/`: Shared utilities across UI and API
    - `account-manager/`: Worker-scoped unique user allocation (`account-manager.ts`)
    - `logger/`: Structured prefix logger (`logger.ts`)
    - `soft-assert/`: Soft assertion aggregator (`soft-assert.ts`)
    - `tag-utils/`: Tag expression evaluator, parser, and tagged test runner (`tag-expression.ts`, `runtime-profile.ts`, `tagged-test.ts`)
    - `utils/`: CLI argument parser (`cli-args.ts`)
  - `src/ui/`: UI automation layer
    - `assertions/`: UI assertion helpers (`ui-assertions.ts`)
    - `components/`: Reusable page widgets/components (`button.component.ts`, `category-card.component.ts`, `modal-dialog.component.ts`, `side-menu.component.ts`, `header.component.ts`)
    - `helpers/`: Browser session launching, element metrics, and card definitions (`browser-session-launch.ts`, `element-metrics.ts`, `home-card-definition.ts`)
    - `pages/`: Page Object classes (`base-page.ts`, `home.page.ts`, `section.page.ts`, `alerts.page.ts`, `browser-windows.page.ts`, `frames.page.ts`, `modal-dialogs.page.ts`, `practice-form.page.ts`)
    - `steps/`: Reusable UI step and action aggregators (`home.steps.ts`, `home-page.steps.ts`, `card-validation.steps.ts`, `alerts.steps.ts`, `browser-windows.steps.ts`, `frames.steps.ts`, `modal-dialogs.steps.ts`, `css-verification.steps.ts`)
  - `tests/`: Test specifications
    - `api/`: API test spec files (`bookstore.spec.ts`)
    - `ui/`: UI test spec files (`home.spec.ts`, `alertsWindows/*.ts`, `homepage/*.ts`)
  - `target/`: All reports, test results, traces, and Allure results (gitignored)

## 2. Commands (Run, Debug, Lint)
- **Run all tests (UI & API via runner):** `npm run test:all` (or `npx playwright test`)
- **Run UI tests only:** `npm run test:ui` (or `npx playwright test --project=ui`)
- **Run API tests only:** `npm run test:api` (or `npx playwright test --project=api`)
- **Run with specific tags and workers:** `npm run test:tags:workers` (or `npm run test:ui -- --brand=demoqa --workers=4 --tags="@ui and @smoke"`)
- **Run a specific test file:** `npx playwright test tests/api/bookstore.spec.ts`
- **Run in headed mode:** `npx playwright test --headed`
- **Run in debug mode:** `npx playwright test --debug`
- **Type check:** `npm run typecheck` (or `npx tsc --noEmit`)
- **Clean Allure / Report targets:** `npm run allure:clean`
- **Generate Allure report:** `npm run allure:generate`
- **Open Allure report:** `npm run allure:open`

## 3. Architecture & Coding Standards
- **Layer Separation of Responsibilities:**
  - **`*.page.ts` (Page Objects):** Extend `BasePage`. Contain raw locators, element getters, page navigation (`goto`), and atomic element actions (click, hover, evaluate styles/boxes). **No assertions (`expect`) and no business workflow logic.**
  - **`*.steps.ts` (Steps / Business Actions):** Encapsulate business logic, sequence multiple Page Object calls, and perform assertions (`expect` or `softAssert`).
  - **`*.spec.ts` (Test Specs):** Define test suites using `createTaggedTest(test)`. Responsible solely for fixture injection, high-level step calls, and calling `softAssert.assertAll()`. **Direct raw `page.locator()` calls or assertions inside `*.spec.ts` are strictly prohibited.**
  - **`*.component.ts` (Components):** Reusable UI building blocks (e.g., `ButtonComponent`, `ModalDialogComponent`) initialized with a root `Locator` or `Page`.
- **Locators & Selectors:**
  - Prioritize semantic test IDs, roles, labels, and stable CSS selectors (`#id`, `.class`, attribute selectors).
  - Avoid brittle positional-only selectors where possible; encapsulate selectors inside Page Objects and Component classes.
- **Waits & Timing:**
  - **Strict Prohibition:** `waitForTimeout()` and hardcoded sleep statements are strictly banned.
  - **Required Approach:** Rely on Playwright's built-in auto-waiting and web-first assertions (`await expect(locator).toBeVisible()`).
- **Naming Conventions:**
  - Test files: `*.spec.ts` (kebab-case or PascalCase depending on directory, e.g., `bookstore.spec.ts`, `home.spec.ts`).
  - Page objects: `*.page.ts` (PascalCase class names ending with `Page`, e.g., `HomePage`, `AlertsPage`).
  - Step classes: `*.steps.ts` (PascalCase class names ending with `Steps`, e.g., `HomeSteps`, `AlertsSteps`).
  - Components: `*.component.ts` (PascalCase class names ending with `Component`, e.g., `ButtonComponent`).

## 4. Fixtures, Auth & Test Data
- **Custom Fixtures (`src/core/fixtures/test-fixtures.ts`):**
  - Centralized fixture extension providing `logger`, `softAssert`, `apiClient`, page objects, and step classes.
  - Automatically manages browser session selection based on test tags (e.g., browser-specific execution profile and incognito/private modes).
- **Worker-Scoped Account Allocation:**
  - Worker-scoped `brandConfig` and `account` fixtures allocate unique test accounts deterministically based on `workerInfo.parallelIndex` via `AccountManager.allocate()`.
  - Prevents test clashes in parallel execution without shared mutable state.
- **Environment & Secrets Management:**
  - Configuration is driven by brand configs (`src/config/brands/`) and runtime options (`src/config/runtime-options.ts`).
  - Environment variables (`process.env.BRAND`, `process.env.WORKERS`, `process.env.TAG_EXPRESSION`) are parsed via CLI arguments or `.env` files (see `.env.example`).
  - Never hardcode credentials or secrets in test files.

## 5. Agent Workflow & Definition of Done
1. **Analyze First:** Before creating any new page, step, component, or test, inspect 1–3 existing equivalent files in the repository to adopt the exact naming conventions, imports, and architectural patterns.
2. **Reuse, Don't Duplicate:** Check existing components (`src/ui/components/`), helpers (`src/ui/helpers/`), and fixtures before writing new utilities.
3. **Execution & Verification (Definition of Done):**
   - After writing or modifying any code, always run type-checking (`npm run typecheck`) and execute the affected test(s) (e.g., `npx playwright test tests/ui/...`).
   - Ensure all tests pass cleanly before completing the task.
