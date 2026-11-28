# Savi AI Widgets — 404 Team Name Not Found

## Partner Intro

- **Partner organization:** Savi Finance
- **Primary contact:** Ralph Maamari
- **Title:** Chief Executive Officer
- **Email:** ralphpalxyz@gmail.com
- **Secondary contact:** Not designated

Savi Finance is a personal finance platform that helps individuals and households organize accounts, understand spending, and track savings goals. Our team extends its existing mobile application with AI-generated financial widgets and natural-language customization.

## Description about the Project

Savi AI Widgets lets users describe the financial information they want to see, review a proposed view, and save it within the Savi Finance mobile app.

Fixed dashboards do not suit every user's needs. Our original scope focuses on creating, saving, refining, and reusing financial widgets without manually building reports. The intended users are individuals and households who want to understand their finances through views suited to their needs.

**Phase 2 extends the project beyond the original MVP scope.** We added bounded custom financial calculations, custom Transactions views, Wallet account-field customization, account-folder actions, and app-theme generation. These additions let users personalize more of the app through Ask Savi. Conversations about a saved widget's figures and month-by-month browsing also extend the original widget workflow. Refinement, Undo, persistence, and authorization remain part of the original requirements rather than being counted again as new Phase 2 features.

This repository contains Team 3's CSC301 deliverable documents. Application code lives in the partner's private [Savi Finance codebase](https://github.com/cheapreats/ce). Our scope is these AI-assisted customization workflows; Savi's existing banking integrations, ledger, authentication, and deployment infrastructure are provided by the partner.

## Key Features

### Original Widget Workflow

| Use case | User-facing behavior | Implementation evidence |
| --- | --- | --- |
| Generate a supported financial view | Describe a view in Ask Savi, confirm its scope, and preview category spending, monthly expense total, expense trend, expense comparison, or a transaction list. | [PR #6593](https://github.com/cheapreats/ce/pull/6593) |
| Compare and save designs | Browse Bar, Donut, and daily Line previews for category spending; other supported views provide one preview. Edit scope before saving one private definition and adding it to Overview. | [PR #6598](https://github.com/cheapreats/ce/pull/6598), [confirmation UI improvements](https://github.com/cheapreats/ce/pull/8394) |
| Reopen and refresh saved widgets | Load the saved definition without regenerating its design, then refresh authorized financial data. | [PR #6586](https://github.com/cheapreats/ce/pull/6586) |
| Manage widget visibility | Browse the widget library and show or hide entries on Overview without deleting the saved widget. | [US-03 documentation](https://github.com/cheapreats/ce/tree/main/docs/ai-widgets/US-03) |
| Refine a saved widget | Request a supported presentation change, compare Before/After, and explicitly Apply or Discard. Undo/Redo navigates accepted design revisions. | [PR #6736](https://github.com/cheapreats/ce/pull/6736) |
| Remove an unwanted widget | Remove a widget from the library and dashboard with confirmation, cancellation, and undo support. Imported copies remain independent. | [PR #6602](https://github.com/cheapreats/ce/pull/6602) |

### Phase 2 Extensions Beyond the Original Scope

| Use case | User-facing behavior | Implementation evidence |
| --- | --- | --- |
| Create a custom financial calculation | Describe a calculation, clarify its meaning, confirm inputs, preview the formula and results, and save a reusable private calculation. Includes monthly net cash flow and supported monetary or percentage outputs. | [PR #8185](https://github.com/cheapreats/ce/pull/8185) |
| Create a custom Transactions view | Choose multiple owned accounts, dates, filters, grouping, comparisons, and supported formulas; preview and apply the result to Transactions as a saved view. | [PR #8481](https://github.com/cheapreats/ce/pull/8481) |
| Customize Wallet account fields | Preview and show supported account details, such as interest rate, credit limit, available credit, utilization, or payment due day, on Wallet cards. Hide fields and undo the change. | [PR #8326](https://github.com/cheapreats/ce/pull/8326) |
| Organize account folders through chat | Review and confirm removal of all account folders, leaving accounts ungrouped; Undo restores the previous grouping. Accounts and transactions are not deleted. | [PR #8468](https://github.com/cheapreats/ce/pull/8468) |
| Design an app theme | Describe an appearance, edit supported colors, try the theme, then Keep or Revert. The saved custom theme belongs to the signed-in account. | [PR #7727](https://github.com/cheapreats/ce/pull/7727) |
| Explore a saved widget's figures | Ask questions about the widget's authorized figures and browse earlier months without overwriting its saved financial scope. | [PR #6736](https://github.com/cheapreats/ce/pull/6736) |

The [D2 review](deliverables/D2/iteration-02-review.md) and [D3 product evolution](deliverables/D3/product-evolution.md) record partner feedback and the development of the original workflow. The tables above describe functionality; the linked PRs provide implementation and verification details.

### Key Use Cases

#### Generate a financial widget

**User story:** As a Savi user, I want to describe a financial view so I can see the information that matters to me.

The user submits a request through Ask Savi and confirms the account, month, and timezone. The backend retrieves authorized financial data and returns a supported view. AI interprets the request; financial amounts come from backend queries and calculations. Unsupported or ambiguous requests are rejected or clarified before creating a saved widget.

#### Preview and choose a design

**User story:** As a Savi user, I want to compare presentations before saving a widget so I can choose one that is easy to understand.

Category spending offers Bar, Donut, and Line through a carousel. Bar and Donut compare categories; Line shows daily spending for the same account, month, and total. Monthly total, expense trend, comparison, and transaction list each provide one preselected preview. Account, month, timezone, and independent transfer/excluded-transaction filters can be edited before saving. Cancelling saves nothing; retrying a save does not create another widget.

#### Save, reopen, and refresh

**User story:** As a Savi user, I want to reopen a saved widget so I can reuse it without repeating my request.

The backend stores the private native definition, including its component tree and financial query plan, separately from refreshed data. The app records dashboard placement on the device. Reopening and refreshing use the stored definition without a generation call. If cloud saving succeeds but dashboard placement fails, the app preserves the saved design and supports retrying placement.

#### Organize the dashboard

**User story:** As a Savi user, I want to choose which widgets appear on Overview so useful information is easy to reach.

The widget library connects built-in and saved entries to Overview visibility preferences. Initial saving adds the widget to Overview; hiding it preserves its cloud definition. Dashboard placement is device-local and scoped to the profile, rather than a replacement for cloud storage.

#### Refine a widget and undo changes

**User story:** As a Savi user, I want to review a supported refinement before accepting it so I can improve a design without starting over.

The saved-widget editor supports conversational presentation changes with Before/After previews, Apply, Discard, and further editing. Accepted revisions support Undo/Redo, and revision checks prevent concurrent edits from silently overwriting each other. Financial scope remains protected during presentation refinement. Questions about figures and earlier-month browsing are additional interactions; browsing does not rewrite the saved period.

#### Remove an unwanted widget

**User story:** As a Savi user, I want to remove a widget I no longer need so my collection stays organized.

Removal updates the library and dashboard, with confirmation, cancellation, and undo support. Imported copies remain independent. Removing an entry does not claim permanent erasure of all historical database records.

#### Create a custom financial calculation

**User story:** As a Savi user, I want to describe a financial calculation so I can answer a personal question without building a spreadsheet.

For a request such as combining spending and savings, Ask Savi clarifies whether the user wants addition or separate displayed values and what "savings" means. The user confirms accounts, dates, timezone, and currency before evaluation. The backend evaluates the validated plan and returns labeled amounts or percentages. The app explains the formula, and authorized source details load on demand. The calculation can be saved, reopened, refreshed, and edited for a new scope without repeating AI interpretation.

Supported operations include addition, subtraction, ratios, scaling, and explicit period comparisons. These are bounded calculations over approved financial inputs, not arbitrary code execution. Incompatible periods, unsupported currency combinations, missing inputs, and division by zero produce explicit errors rather than invented values.

#### Create a custom Transactions view

**User story:** As a Savi user, I want to describe how to organize my transactions so I can inspect relevant activity without rebuilding filters each time.

The user can combine owned accounts, a supported date range, search or category filters, category/merchant grouping, comparison periods, and a supported formula. The preview shows the resulting summary and scope. **Apply to Transactions** activates and saves the view, reusing an identical saved view when available. Saved views appear in a carousel and support grouping, details, renaming, and deletion. Relative periods advance when reopened; fixed periods retain their dates.

Cancelling before Apply leaves Transactions unchanged. If saving fails after applying, the app distinguishes the active view from its saved state. Oversized queries ask the user to narrow the scope.

#### Customize Wallet account fields

**User story:** As a Savi user, I want relevant account details visible on Wallet cards so I can check them without opening each account.

Ask Savi prepares a proposal for one account using the requested supported fields. The user confirms the account, reviews a native Wallet preview, and chooses **Show on Wallet**. The catalog covers rates, credit limits and utilization, loan terms and payments, statement/payment days, and applicable dates. Missing or inapplicable fields are not fabricated. Owners can change the displayed fields; collaborators can see the owner's selection. Fields can be hidden from Wallet with Undo.

#### Organize account folders through chat

**User story:** As a Savi user, I want to remove account grouping through Ask Savi so I can return to an ungrouped Wallet.

The confirmation card lists the device's account folders before the user chooses **Remove all folders**. The action changes local grouping only. Undo restores the previous grouping, including automatically generated groups, while that card remains mounted; it is not a persistent history after reopening the chat. This workflow does not create, rename, or remove an individual named folder.

#### Design an app theme

**User story:** As a Savi user, I want to describe an app appearance and try it before saving so I can personalize Savi comfortably.

Ask Savi proposes a named theme with supported colors, roundness, and text-size presets. The user can edit colors and select **Try it** without saving. **Keep** saves the custom theme to the signed-in account; **Revert** restores the previous appearance. Settings can select or remove the saved theme. Validation checks supported properties and specified contrast pairs; this feature customizes theme tokens rather than generating arbitrary screen layouts.

### Scope and Remaining Work

The original MVP remains the baseline for the widget lifecycle. Phase 2 adds the capabilities above beyond that original scope; it does not make every conceivable natural-language request executable. Calculations use approved operations and inputs, custom Transactions views have bounded dates and query sizes, and Wallet proposals target one account. The original monthly-widget selector remains single-account even when several choices are listed.

Calculation version 1 uses a single supported currency with two minor-unit digits and does not perform currency conversion. Theme changes affect components that consume the supported theme tokens; they do not replace every fixed style in the app. Reusable design sharing and arbitrary user-generated executable code are outside the walkthroughs documented here.

## Instructions

### Access the System

The features run within the existing Savi Finance mobile application. This course repository contains documentation, not a runnable copy of the app.

1. Choose a workflow and its owner from the [Team 3 feature PR table](deliverables/D4-verification.md#test-version-matrix), then use the matching [D4 version notes](deliverables/D4-verification.md#version-notes) for the mobile client and backend. PR links show the team’s implementation; SHAs identify the test snapshot. The D4 tag alone does not contain all open features.
2. Ask the feature owner listed in [D4 submission](deliverables/D4.md) for that revision's installable test build and sample-data setup. Contact Kaiwen Yang or Yifei Yang for calculations, Ethan Duan for Transactions views, Junhua Zhou for refinement/themes, Tina Gao for design selection, and Jerry Wang for Wallet/folders. Request credentials through the team's existing private channel, not a public issue.
3. On iOS, the partner publishes a [development-client download](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/sba-mobile/development-client.md). This is a development shell, not proof of a D4 feature build: confirm native compatibility, connect it to Metro at the selected commit, and use the matching backend. Developers can instead follow Local Setup below.
4. Sign in with the authorized test account, confirm the sample accounts and period with the owner, then follow the relevant walkthrough and its expected result. A theme test additionally needs `app_theme_generation` enabled.

**Access limitation:** No revision-matched, installable D4 client or development API URL is published in these submission documents. The partner development client is not a self-contained D4 distribution. The owner must supply the build/backend pairing before an external reviewer can test without setting up development tools. The recording below provides a visual walkthrough, not a substitute for that access.

### User Walkthrough

Use sample accounts with income, expenses, refunds, and transfers, plus a period without eligible transactions. Theme generation requires the configured `app_theme_generation` feature flag and a compatible client. The following examples describe desired requests; account names and periods should match the test data.

### Create a financial view

1. Open **Ask Savi** and enter a request such as "Show my monthly expenses by category."
2. Confirm an account, month, and timezone. Review the transfer and excluded-transaction switches; use **Filter details** for their rules.
3. Generate the preview and check its scope, labels, and amounts. For category spending, browse the Bar, Donut, and daily Line designs.
4. Use **Edit** to change scope before saving, or cancel to leave the preview unsaved.
5. Choose a design and save it to the dashboard. Use **View widget** to locate the saved result.

**Expected result:** One private definition is saved and appears on Overview. The selected monthly comparison uses that month and the previous calendar month. Empty data and failed retrieval are distinguished from valid zero spending.

### Reopen and organize widgets

1. Open **Customize Widgets** and locate a saved widget using the library's search or filters.
2. Open it and refresh its financial data without generating a new design.
3. Show or hide the widget on Overview, then return to Overview to check the result.

**Expected result:** Hiding preserves the saved definition. Reopening uses the saved scope and current account permissions; device placement and the cloud definition have separate storage responsibilities.

### Refine or remove a widget

1. Open a saved native widget and request a supported presentation change.
2. Compare Before/After, then Apply or Discard. Use Undo/Redo to inspect accepted revisions.
3. Ask a question about its figures, or browse earlier months on a supported monthly widget. Return to the saved month before editing its design.
4. To remove a widget, open its removal menu. First cancel to check that it remains available, then confirm and check the library and dashboard. Use undo if offered.

**Expected result:** Unaccepted previews do not replace the saved definition. Design refinement preserves financial scope; browsing does not save a different month. Removal affects the selected widget, not imported copies.

### Create and reuse a custom calculation

1. Ask for a calculation such as "Show my spending plus transfers into savings for November."
2. Answer clarification questions and confirm the exact accounts, period, timezone, and currency.
3. Review the formula, labeled result, and available source details before saving.
4. Save the calculation, reopen it from saved calculations or Overview, and refresh it.
5. Edit its account or date scope, preview the result, then save or cancel the edit.

**Expected result:** The backend computes the result from authorized data. A saved scope edit retains the widget's identity and dashboard placement; cancellation preserves the previous definition. Refreshing does not ask the model to rebuild the formula.

### Create a custom Transactions view

1. Explicitly ask for a Transactions view, for example "Create a Transactions view of last month's restaurant expenses grouped by merchant."
2. Review accounts, dates, filters, grouping, and any comparison or formula in the preview and Details sheet.
3. Choose **Apply to Transactions**, then open Transactions and select the saved view in the carousel.
4. Open a group to inspect its transactions. Change the view and save changes or save as a new view when needed.

**Expected result:** The summary, grouping, and transaction list use the selected scope. Undo clears the active custom view and removes only a saved view newly created by that Apply. It preserves an existing identical saved view and does not restore a previously active view.

### Personalize the Wallet

1. Ask to show an applicable field, such as the interest rate on a savings account.
2. Confirm the account, review the preview, and choose **Show on Wallet**. Open Wallet to check the field.
3. Hide the field and use Undo to restore it.
4. Separately, ask to remove all account folders. Review the listed folders, confirm removal, and use Undo to restore grouping.

**Expected result:** Account-field preferences are saved on the account. Folder removal affects only local grouping; accounts, balances, and transactions remain intact.

### Try and save a theme

1. Ask for a theme in Ask Savi, or open **Account → Theme → Create a theme with Ask Savi**.
2. Review the proposal and adjust its supported colors.
3. Choose **Try it**, inspect the app, then **Revert** to check that the previous theme returns.
4. Try the theme again and choose **Keep**. Use theme settings to select or remove the saved theme.

**Expected result:** Trying a theme is temporary; keeping it saves the account's custom theme. A failed save leaves the trial available rather than claiming success.

## Development Requirements

### Technologies

| Technology | Purpose |
| --- | --- |
| TypeScript and React Native | Mobile screens, native rendering, preview cards, and interaction logic. |
| Expo / EAS | Mobile development and build tooling used by the partner application. |
| Styled Components and Savi UI components | Styling and integration with the app's theme system. |
| Go and Bazel | Backend RPC handlers, authorized queries, calculation evaluation, builds, and tests. |
| MongoDB | Private widget definitions and revisions, saved views, account fields, and custom-theme settings. |
| Redux and AsyncStorage | Active UI state, caches, device placement, and local folder preferences. |
| OpenRouter | Server-side model access for bounded request interpretation and proposals. |
| Git and GitHub Actions | Source control, pull requests, review, and automated checks. |

The earlier plan mentioned Gemini Flash / Antigravity for AI-related work. The application integration described here uses the shared OpenRouter client; development assistants are separate from runtime dependencies.

### Prerequisites

Developers need Git, Node.js and npm compatible with the partner repository, the Go/Bazel toolchain, Docker for local service dependencies, and a supported mobile device or emulator. iOS simulator development requires macOS and Xcode; Android development requires the Android SDK and emulator setup.

Use the versions and platform instructions in the partner repository rather than installing arbitrary latest releases. Access to the private codebase and authorized development configuration is required.

### Local Setup

1. Clone the [partner repository](https://github.com/cheapreats/ce) and check out the revision for the feature being tested. The [D4 release (`D4-team3`)](https://github.com/cheapreats/ce/releases/tag/D4-team3) tags the `main` commit that contains the merged widget workflow, and pins each feature still under partner review to its own commit; [D4 submission](deliverables/D4.md) lists the same revisions. The open feature branches conflict with each other, so run each open feature from its own commit rather than combining them. Custom Transactions views ([cheapreats/ce#8481](https://github.com/cheapreats/ce/pull/8481)) are stacked on custom calculations ([cheapreats/ce#8185](https://github.com/cheapreats/ce/pull/8185)), so its commit includes both.
2. Follow the partner's [local-development instructions](https://github.com/cheapreats/ce/blob/main/docs/agents/local-development.md) and [Docker-backed setup](https://github.com/cheapreats/ce/blob/main/dev/README.md). Install mobile dependencies from `sba-mobile/` with `npm ci`.
3. Prepare the [API configuration](https://github.com/cheapreats/ce/blob/main/sf1/api/.env.example) and [mobile configuration](https://github.com/cheapreats/ce/blob/main/sba-mobile/.env.example). Set the mobile API address for the device or emulator. Keep provider keys on the server; `EXPO_PUBLIC_*` values are bundled with the app and must not contain secrets.
4. Start the backend and its local dependencies using the documented setup, then run `make dev-status` from the partner repository root. Configure authorized model access for natural-language walkthroughs; deterministic test fixtures can exercise supported local flows without a live model.
5. From `sba-mobile/`, build and launch the development client:

   ```bash
   npm run ios
   # Or, for Android:
   npm run android
   ```

   For an already installed compatible development client, start Metro with:

   ```bash
   npx expo start --dev-client
   ```

6. Use the partner's [documented test-account setup](https://github.com/cheapreats/ce/blob/main/sba-mobile/e2e/README.md), prepare representative sample data, and follow the walkthroughs above. Confirm that required feature flags and client capabilities are enabled for the test build.

The platform scripts do not replace dependency or native build setup. Backend services use the repository's Go/Bazel workflow. Secrets and account credentials belong in approved private configuration, not this README.

### External Dependencies and Third-Party Software

The mobile app uses React Native, Expo, Styled Components, native rendering components, and local storage packages. Backend services use external Go modules and the shared OpenRouter client. Frontend dependencies are tracked in project manifests and lockfiles; backend dependencies are tracked in the Go module and Bazel configuration. Third-party dependencies remain subject to their respective licenses.

Model use differs by workflow. Calculation planning sends the user's request, clarifications, and schema instructions rather than backend-fetched financial inputs. Saved-widget questions and refinement can include the widget's authorized figures in the model request. Financial calculation results are computed by backend code; model-written explanations should still be checked against the displayed data.

### Architecture

- **Mobile:** Native React Native components display confirmation, preview, editing, and saved-result states. Client services validate response contracts and guard against stale responses after profile changes.
- **Backend:** Go JSON-RPC handlers authenticate callers, validate scopes and definitions, read authorized financial data, and persist accepted changes.
- **AI integration:** Ask Savi routes requests to bounded tools. Models interpret intent and propose structured definitions; financial authorization is enforced independently by backend code.
- **Widget contract:** An artifact contains the native component tree, a plan describes required financial bindings, and a snapshot contains values for those bindings. The renderer accepts supported components rather than executing generated application code.
- **Calculation contract:** A versioned plan describes approved inputs and expression operations. The Go backend evaluates it with exact rational arithmetic and explicit rounding. The mobile app checks the returned plan hash and renders typed results; it does not execute financial formulas on the device.
- **Custom interfaces:** Transactions views extend saved-filter contracts, Wallet fields extend account preferences, account-folder removal changes device-local grouping preferences, and themes use validated theme tokens. Each workflow reuses the relevant native screen instead of replacing the app with generated screens.

| Stored content | Persistence and ownership |
| --- | --- |
| Native widgets and calculations | Private backend definitions with revision checks; refreshed data is separate from the definition. |
| Dashboard placement | Device-local, profile-scoped preferences and recoverable initial placement. |
| Custom Transactions views | Existing saved-filter documents with an additional validated view definition. |
| Wallet fields | Account-level `walletFields` preferences; changing them requires ownership. |
| Custom theme | One backend custom-theme record per authenticated Identity, shared across its profiles. Built-in theme choice is device-local. |
| Account folders | Device-local grouping preferences; removing folders does not delete financial records. |

See the [widget architecture and contracts](https://github.com/cheapreats/ce/tree/main/docs/ai-widgets/US-03), [calculation design](https://github.com/cheapreats/ce/blob/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/docs/ai-widgets/custom-financial-calculations.md), and [theme documentation](https://github.com/cheapreats/ce/blob/main/sba-mobile/theme/README.md) for implementation details.

### Non-Functional Requirements

| Requirement | Implementation and evidence |
| --- | --- |
| Authorized access | Backend handlers check profile and resource ownership independently of model output. Financial account access is rechecked when data is loaded. Handler and hermetic tests cover foreign accounts and saved definitions. |
| Safe AI interpretation | Generated component trees and calculation plans are untrusted input. Allowlisted operations, strict fields, type checks, and complexity limits constrain execution. Malformed JSON and unsupported plans are covered by validation tests. These controls reduce prompt-injection impact; they do not guarantee that every model interpretation is correct. |
| Financial correctness | Custom formula evaluation uses exact rational arithmetic and controlled rounding; financial inputs follow the selected currency and authorized data scope. Tests cover refunds, splits, transfers, zero denominators, missing inputs, and mixed currencies. Missing or failed data is not silently replaced with zero. |
| Reliable persistence | Widget/calculation creation uses duplicate-save protection and revision checks; initial widget placement can be recovered separately. Tests cover repeated saves, concurrent definition edits, cancellation, Undo/Redo, and failed updates. Other configuration workflows retain their own save and Undo semantics. |
| Bounded resource use | Calculation requests have expression limits, a 20-second deadline, and process-local rate/concurrency limits. Custom Transactions summaries reject scopes exceeding 5,000 matching rows. Security tests exercise admission and complexity bounds; these are resource controls, not latency benchmarks. |
| Compatibility and maintainability | Versioned plans, advertised client capabilities, shared validators, and native renderers keep additions modular. Compatibility tests cover older request payloads and preservation of saved-view fields during unrelated updates. |
| Usability and accessibility | Carousels, concise confirmation copy, explicit save states, reversible previews, accessible labels, and minimum touch targets support the workflow. Theme validation checks specified contrast pairs. Component tests and feature-specific device walkthroughs provide evidence without implying full accessibility certification. |

### Testing

The project includes mobile unit/component tests, Go validation and handler tests, and database-backed hermetic RPC scenarios. Together they test both normal user workflows and failure boundaries.

| Area | Coverage and representative test locations |
| --- | --- |
| Widget creation and persistence | Confirmation, consistent previews, selection, cancellation, repeated save, and placement recovery. `widgetDesignSlice.spec.ts`, `WidgetDesignMessage.spec.tsx`, and `monthly-widget-design-rpc.hermetic.ts`. |
| Custom calculations | Exact arithmetic, invalid operands, ownership, rate limits, plan-hash validation, revisions, and refresh. `sf1/widgettree/calculation_test.go`, `manage_ai_widgets/calculation_security_test.go`, `customCalculationService.spec.ts`, and `customCalculation-rpc.hermetic.ts`. |
| Custom Transactions views | Apply/save/Undo, grouping, bounded queries, currency-separated summaries, saved-view compatibility, and profile-switch races. `CustomViewPreviewCard.spec.tsx`, saved-filter handler tests, and `listTransactions-custom-view-rpc.hermetic.ts`. |
| Wallet fields and folders | Explicit confirmation, missing/inapplicable values, owner-only updates, show/hide/Undo, and no folder write before confirmation. `AccountFieldWidgetChatCard.spec.tsx`, `AccountFoldersChatCard.spec.tsx`, and `updateAccount-walletFields-rpc.hermetic.ts`. |
| Theme customization | Theme validation, trial/Keep/Revert, account persistence, and older-client capability handling. `theme/customTheme.spec.ts`, `components/theme/accountTheme.spec.ts`, and `appTheme-rpc.hermetic.ts`. |
| Saved-widget refinement | Scope preservation, proposal validation, stale revisions, Apply/Undo/Redo, and retry behavior. `widgetRefinementService.spec.ts`, `widgetRefinementSlice.spec.ts`, and `refineAiWidget-rpc.hermetic.ts`. |

Feature PRs also record simulator walkthroughs and screenshots for preview, confirmation, saving, reopening, and reversible changes. Coverage is feature- and platform-specific. Deterministic fixtures test repeatable UI/data paths; a natural-language walkthrough additionally exercises model interpretation. Use sample data for both, and keep credentials and financial details out of published evidence.

### Automated Testing and Review Evidence

The partner's existing CI infrastructure runs automated checks for our changes. The course repository holds the submission documents; the linked implementation evidence requires access to the private partner repository.

| Area | Evidence |
| --- | --- |
| Pull-request CI | [Required Checks](https://github.com/cheapreats/ce/blob/main/.github/workflows/required-checks.yaml) selects checks by changed paths. The [mobile and Go jobs](https://github.com/cheapreats/ce/blob/main/.github/workflows/ci_pr.yaml) run Jest, Bazel, type checks, lint, and build verification. |
| Backend integration | Hermetic scenarios in `smoke-tests/hermetic/definitions/` exercise authenticated RPCs, standalone MongoDB persistence, ownership, compatibility, and financial invariants using synthetic data. |
| Review and regression testing | Feature PRs document behavior and test coverage. Partner feedback drives follow-up UI and interaction regressions, including confirmation copy and account selection. |
| Infrastructure ownership | Savi manages the self-hosted runners, secrets, deployment services, and branch protections. We extend feature tests and use this infrastructure rather than claiming to have built the partner's CI platform. |

Run tests from the feature revision that contains them. The open branches are separate; the following test files are not all present in the tagged release or in one combined checkout.

| Checkout | Focused mobile test command (from `sba-mobile/`, after `npm ci`) |
| --- | --- |
| Tagged D4 release | `npm test -- --runInBand theme/customTheme.spec.ts` |
| Calculations D4 commit | `npm test -- --runInBand services/widgets/customCalculationService.spec.ts` |
| Transactions D4 commit (includes calculations) | `npm test -- --runInBand services/widgets/customCalculationService.spec.ts components/custom-views/CustomViewPreviewCard.spec.tsx` |
| Refinement D4 commit | `npm test -- --runInBand services/widgets/widgetRefinementService.spec.ts` |
| Wallet fields D4 commit | `npm test -- --runInBand AccountFieldWidgetChatCard.spec.tsx` |
| Account folders D4 commit | `npm test -- --runInBand AccountFoldersChatCard.spec.tsx` |

See the [team feature PRs](deliverables/D4-verification.md#test-version-matrix), [version notes](deliverables/D4-verification.md#version-notes), and [observed CI results](deliverables/D4-verification.md#ci-results-for-the-submitted-revisions) for the implementations, exact test commits, successful jobs, and unresolved checks. Author-reported local tests and a successful individual job do not establish a green full suite.

Use the mobile package's configured lint and type checks, and run relevant backend tests through Bazel from `sf1/`, for example:

```bash
cd sf1
bazel test //widgettree/... //api/rpc/handlers/manage_ai_widgets/... --test_output=errors
```

For the calculations or Transactions revision, after starting the documented local test services and checking `make dev-status`, run the applicable hermetic scenario from the partner repository. The Transactions scenario requires the Transactions revision:

```bash
cd smoke-tests/hermetic
npm ci
npm run test:hermetic:filter -- customCalculation
npm run test:hermetic:filter -- listTransactions-custom-view
```

Follow the verification rules at the selected commit for required presubmit and API/model hermetic gates. Run the relevant checks from the partner repository root; these are application checks, not checks provided by this documentation repository. Individual PRs contain revision-specific execution records. The [NFR evidence map](deliverables/D4-verification.md#non-functional-requirements-evidence) links the stated requirements to their test sources and recorded results.

## Deployment and GitHub Workflow

### Task Management

Jira is the main task-management tool. Larger features are divided into smaller tickets with assigned owners and priorities. GitHub pull requests track code changes, while Slack and meeting minutes record blockers, decisions, and partner feedback.

### Branching, Pull Requests, and Review

1. Split work by use case and agree on shared structures and interfaces before connecting dependent features.
2. Develop focused changes on descriptive feature or fix branches. Use stacked PRs when one feature depends on another, such as custom Transactions views reusing the calculation evaluator.
3. Include the change's purpose, relevant tests, and UI evidence in the PR. Run required checks and the applicable mobile, backend, and hermetic tests.
4. Review changes through GitHub, address partner feedback, and resolve integration conflicts under the partner's repository policies.
5. Keep course deliverables in this repository and application code in the partner repository. Record technical decisions and feedback in the iteration review.

Use descriptive branch names such as `feat/<ticket-id>-<description>`, `fix/<ticket-id>-<description>`, or `docs/<description>`. Keep commits focused and PR descriptions clear about behavior, dependencies, and verification. Human review remains part of the workflow alongside automated testing.

### Deployment

| Environment | Automation and verified evidence |
| --- | --- |
| Local development | Docker-backed dependencies, Go/Bazel services, and an Expo development client. Run the selected feature commit with authorized sample accounts. |
| Partner development configuration | The [Railway workflow](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.github/workflows/railway-config.yaml) plans/applies the declared development configuration on a `main` push. [D4 development sync succeeded](https://github.com/cheapreats/ce/actions/runs/46097898155/job/140833883138) at `e663f4ebbc`. This proves configuration reconciliation, not a deployed development API. |
| Partner production configuration | The same workflow separately reconciles production. [D4 production sync succeeded](https://github.com/cheapreats/ce/actions/runs/46097898155/job/140833883228) at `e663f4ebbc`. Repository-backed application deployments are managed by Railway independently. |
| Mobile distribution | The partner's [iOS EAS workflow](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.github/workflows/expo_build_ios.yaml) is manually dispatched. Do not count it as automatic mobile deployment or as a revision-matched D4 test build. |

**Two-environment evidence boundary:** Both configuration jobs succeeded, but the [Railway configuration](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.railway/README.md) lists only two development services, and configuration apply does not verify application startup or health. These records alone do not prove automatic deployment of the runnable application to both dev and production. The [verification guide](deliverables/D4-verification.md#deployment-evidence) records what remains to be demonstrated: application service deployment, source revision, and a feature smoke test in each environment.

The [production topology](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/docs/production-topology.md) describes the partner services. The [API health endpoint](https://api-v2.financesavi.com/healthz) is a basic availability check, not proof that an open PR is live. The [D4 release](https://github.com/cheapreats/ce/releases/tag/D4-team3) and [D4 submission](deliverables/D4.md) identify the tagged baseline and separately pinned features.

### GitHub Actions Resource Policy

- This course repository has no Actions workflows in the reviewed revision. Application checks run in the partner repository; keep their usage separate when reporting the course organization's allowance.
- The pinned [CI workflow](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.github/workflows/ci_pr.yaml) uses explicit self-hosted runners, cancels superseded PR runs, and sets per-job timeouts (30–150 minutes by job). The [Required Checks workflow](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.github/workflows/required-checks.yaml) selects work by changed paths and has its own timeouts. These controls bound execution; self-hosting alone is not proof of compliance with the course's complete policy.
- Configuration applies serialize per environment without cancelling an in-flight apply. Do not trigger full test/build/deployment runs just to collect screenshots or make the documentation appear green.
- CI requests 90-day artifact retention, but the observed calculation job reports that the repository caps it to 7 days. Confirm the course's required retention and numeric usage cap against the original D3 policy; that policy text and a course billing/usage export are not included in the submission evidence. Compliance with the cap is therefore not claimed here.
- Before handover, the team must record the applicable D3 cap and remaining allowance, retain the relevant run links, and ensure required frontend/backend jobs pass on the submitted revision. See [CI evidence and gaps](deliverables/D4-verification.md#ci-results-for-the-submitted-revisions).

### Maintenance

For feature-level handover, use the contacts and pinned revisions in [D4 submission](deliverables/D4.md); partner release approval, runtime secrets, and mobile distribution remain with Savi. The [setup, diagnostics, and rollback checklist](deliverables/D4-verification.md#maintainer-handover-and-recovery) identifies configuration files, health/log checks, and the partner's reviewed rollback process. Contacts identify the original implementers, not a new long-term support agreement.


- Keep backend validators, client contracts, and native renderers aligned when adding calculation operations, view capabilities, or Wallet fields.
- Preserve existing client payloads and stored definitions when extending contracts; run compatibility and persistence tests alongside new-feature tests.
- Recheck authorization on data refresh and clear profile-specific UI state on sign-out or profile changes.
- Use the backend's `WIDGET_CALCULATION_DISABLED_OPERATIONS` setting to disable specified calculation operations when needed; stored definitions and history remain readable. Follow the partner's configuration procedures.
- Diagnose local services with `make dev-status` and use the partner's [operational playbooks](https://github.com/cheapreats/ce/tree/main/docs/infra_playbooks) for service maintenance. Do not log secrets or full financial payloads.

## Coding Standards and Guidelines

Follow the existing Savi codebase conventions, use descriptive names, and keep changes focused. Format Go code with `gofmt` and use the frontend's configured formatting and linting tools. Validate generated definitions before rendering or evaluation, and document important API or configuration changes.

Keep UI behavior consistent with Savi components. Keep financial values backed by authorized queries, preserve supported contracts across the mobile/backend boundary, and add regression coverage when fixing defects. Comments and documentation should describe implemented behavior.

## Deliverable Documents

- [D4 submission: release, pull requests and owners](deliverables/D4.md)
- [D4 testing, CI/deployment evidence, and handover](deliverables/D4-verification.md)
- [D3 individual contributions](deliverables/D3/Individual_Contributions_Deliverable3.md)
- [D3 product evolution](deliverables/D3/product-evolution.md)
- [D2 individual contributions](deliverables/D2/Individual_Contributions_Deliverable2.md)
- [D2 review and retrospective](deliverables/D2/iteration-02-review.md)
- [D1 MVP specification](deliverables/D1/mvp.md)
- [D1 technical design](deliverables/D1/technical-design.md)
- [D1 implementation and validation plan](deliverables/D1/implementation-and-validation-plan.md)

The D1 documents record the original requirements and design. D2, D3 and D4 documents preserve the work and decisions for those deliverables. This README describes the widget workflow and the additional Phase 2 capabilities, with implementation references for each.

## Phase 2 Improvement Highlight

Phase 2 goes beyond the original widget-focused scope: users can request bounded financial calculations, save custom Transactions views, choose Wallet fields, remove account grouping, and design an app theme. These additions reuse the partner's authentication, financial data, native UI, and storage while adding validated contracts, explicit confirmation, reversible interactions, and feature-specific tests. The original widget workflow also gains clearer previews, safer editing, and conversational exploration of its figures.

### Demo Video

https://github.com/user-attachments/assets/108cd13b-0c02-4933-913a-c606b961ffe6

Recorded Ask Savi walkthrough and project learnings (5 min 45 sec, with music). Feature availability is determined by the version matrix above; the recording is not an installable release or evidence that all branches are deployed together.
