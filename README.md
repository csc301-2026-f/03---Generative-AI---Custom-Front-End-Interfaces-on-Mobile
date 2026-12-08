# Savi AI Widgets — 404 Team Name Not Found

This is the user and partner guide for Team 3's contribution to Savi Finance. The D5 handoff refresh was checked against CE on **December 7, 2026 (Toronto)**.

- **Use the application:** [access and sign-in](#access-the-system), [walkthroughs](#user-walkthrough), [recovery and data management](#recovery-and-data-management).
- **Develop and maintain it:** [developer handoff](docs/developer-handoff.md), including setup, code locations, tests, configuration, and recovery.
- **Choose a reproducible version:** [current implementation status and version notes](deliverables/D5-handoff.md). [D4 evidence](deliverables/D4-verification.md) remains a historical record.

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

**Phase 2 extends the project beyond the original MVP scope.** Our implementations cover bounded custom financial calculations, budget progress and spending forecasts, custom Transactions views, Wallet account-field customization, Wallet layout synchronization and folder actions, and app-theme generation. The final delivery includes the latest team PRs after Savi integrates them; the tables below record their current merge status. These additions let users personalize more of the app through Ask Savi. Conversations about a saved widget's figures and month-by-month browsing also extend the original widget workflow. Refinement, Undo, persistence, and authorization remain part of the original requirements rather than being counted again as new Phase 2 features.

This repository contains Team 3's CSC301 deliverable documents. Application code lives in the partner's private [Savi Finance codebase](https://github.com/cheapreats/ce). Our scope is these AI-assisted customization workflows; Savi's existing banking integrations, ledger, authentication, and deployment infrastructure are provided by the partner.

## D5 Delivery Scope

The final D5 delivery is the combined Savi application containing the already-merged widget/theme work and **all of Team 3's current final PRs**, listed in the [delivery version notes](deliverables/D5-handoff.md#version-notes). The team has confirmed this scope. Open PRs remain in scope and are awaiting Savi's internal merge scheduling.

Savi automatically deploys merged CE changes through its existing deployment process. Savi's staff already manage the environments, credentials, feature rollout, and application distribution. These responsibilities remain within Savi's established operation. Future contributors can use the [developer guide](docs/developer-handoff.md) for local setup and maintenance.

The tables distinguish the agreed final functionality from its current integration status. The team-designated [demo/all-unmerged](https://github.com/cheapreats/ce/tree/demo/all-unmerged) branch provides the combined snapshot for [final-delivery validation](#final-delivery-validation) while Savi schedules the official merges. The tested snapshot includes the 10 PR heads captured for that run and integration-specific conflict resolutions. Yifei Yang's library extension [#9084](https://github.com/cheapreats/ce/pull/9084) and Yiting Gao's setup/preview improvements [#9107](https://github.com/cheapreats/ce/pull/9107) are also in final delivery, but their current revisions are outside that tested snapshot; their separate verification is recorded below.

## Key Features

### Original Widget Workflow

| Use case | User-facing behavior | Implementation evidence | Source status, December 7 |
| --- | --- | --- | --- |
| Generate a supported financial view | Describe a view in Ask Savi, confirm its scope, and preview category spending, monthly expense total, expense trend, expense comparison, or a transaction list. | [PR #6593](https://github.com/cheapreats/ce/pull/6593) | Merged |
| Preview, customize, and save views | Preview category spending through Bar/Donut/daily Line designs, plus monthly totals, trends, comparisons, and transaction lists. Choose account/month/timezone, inspect expanded chart/Values, and save one private widget to Overview. | [PR #6598](https://github.com/cheapreats/ce/pull/6598), [PR #8394](https://github.com/cheapreats/ce/pull/8394), [PR #8460](https://github.com/cheapreats/ce/pull/8460), [PR #9107 — Yiting Gao](https://github.com/cheapreats/ce/pull/9107) | Core flow merged; #9107 setup/preview improvements open. |
| Reopen and refresh saved widgets | Load the saved definition without regenerating its design, then refresh authorized financial data. | [PR #6586](https://github.com/cheapreats/ce/pull/6586) | Merged |
| Manage widget visibility | Search/filter the library and show or hide entries on Overview without deleting the saved widget. | [PR #6586](https://github.com/cheapreats/ce/pull/6586), [US-03 guide](https://github.com/cheapreats/ce/tree/main/docs/ai-widgets/US-03) | Merged |
| Find widgets with scoped filters and sorting | Combine placement, type, date and word-based search; see contextual counts, remove criteria, and sort the library. Restore type/placement/sort per personal profile on this device without changing dashboard order. | [PR #9084 — Yifei Yang](https://github.com/cheapreats/ce/pull/9084) | Open; mobile-only; independent of #8185 |
| Refine a saved widget | Request a supported presentation change, compare Before/After, and explicitly Apply or Discard. Undo/Redo navigates accepted design revisions. | [PR #6736](https://github.com/cheapreats/ce/pull/6736) | Open; use its feature snapshot |
| Remove an unwanted widget | Remove a widget from the library and dashboard with confirmation, cancellation, and undo support. Imported copies remain independent. | [PR #6602](https://github.com/cheapreats/ce/pull/6602) | Merged |

### Phase 2 Extensions Beyond the Original Scope

| Use case | User-facing behavior | Implementation evidence | Source status, December 7 |
| --- | --- | --- | --- |
| Create a custom financial calculation | Clarify a calculation, confirm inputs, preview its formula and results, and save a reusable private calculation. Includes monthly net cash flow and supported monetary or percentage outputs. | [PR #8185](https://github.com/cheapreats/ce/pull/8185) | Open |
| Track budgets and forecast spending | Confirm a month/timezone, compare monthly or category budgets with posted spending, or estimate next-month spending from the last three complete months. Save and reuse the native widget. | [PR #8883](https://github.com/cheapreats/ce/pull/8883) | Open; depends on #8185 |
| Create a custom Transactions view | Choose owned accounts, dates, filters, grouping, comparisons, and supported formulas; preview and apply a saved Transactions view. | [PR #8481](https://github.com/cheapreats/ce/pull/8481) | Open; depends on #8185 |
| Customize Wallet account fields | Preview supported saved account details, including rates, credit limits/utilization, and applicable payment fields. Show or remove them with confirmation and Undo. | [PR #8326](https://github.com/cheapreats/ce/pull/8326) | Open |
| Sync the personal Wallet layout | Synchronize folders and account order between devices, with offline edits and revision-conflict handling. | [PR #8468](https://github.com/cheapreats/ce/pull/8468) | Open; requires `wallet_layout_sync` |
| Read or remove folders through chat | Read synced personal folders; review a card before removing one folder or all folders. Accounts and transactions remain intact. | [Read #8896](https://github.com/cheapreats/ce/pull/8896), [confirm changes #9046](https://github.com/cheapreats/ce/pull/9046) | Open; depends on layout sync; changes also require `ask_savi_folder_changes` |
| Design an app theme | Describe an appearance, edit supported colors, try the theme, then Keep or Revert. The saved theme belongs to the signed-in account. | [PR #7727](https://github.com/cheapreats/ce/pull/7727) | Merged; requires `app_theme_generation` |
| Explore a saved widget's figures | Ask about authorized figures and browse earlier months without overwriting the saved financial scope. | [PR #6736](https://github.com/cheapreats/ce/pull/6736) | Open |

**Availability:** All listed team features form the agreed final delivery after Savi merges the current PRs. Until that integration/deployment completes, an installed app may expose only the merged and enabled subset. Savi controls rollout flags, including those for Wallet sync/folder actions. For pre-merge review, use the matching client/backend snapshot in the [version notes](deliverables/D5-handoff.md#version-notes); for normal access, use [the existing application route](#access-the-system).

The [D2 review](deliverables/D2/iteration-02-review.md) and [D3 product evolution](deliverables/D3/product-evolution.md) preserve earlier partner feedback. The [handoff record](deliverables/D5-handoff.md#partner-feedback-and-product-changes) connects documented feedback to the current implementation and remaining integration work.

### Key Use Cases

#### Generate a financial widget

**User story:** As a Savi user, I want to describe a financial view so I can see the information that matters to me.

The user submits a request through Ask Savi and confirms the account, month, and timezone. The backend retrieves authorized financial data and returns a supported view. AI interprets the request; financial amounts come from backend queries and calculations. Unsupported or ambiguous requests are rejected or clarified before creating a saved widget.

#### Preview, customize, and save a financial view

**User story:** As a Savi user, I want to inspect and adjust a financial view before saving it so the widget matches what I want to understand.

The preview-and-save flow supports five financial views:

- **Expenses by category:** compare Bar, Donut, and daily Line presentations through a carousel. They use the same account, month, and total; Bar/Donut show categories, while Line shows daily spending.
- **Monthly expense total:** review the selected month's total spending.
- **Expense trend:** inspect daily spending across the selected month.
- **Expense comparison:** compare the selected month with the previous calendar month, distinguishing zero spending from unavailable data.
- **Transaction list:** review the transactions included in the confirmed scope.

Users can customize and inspect the result before saving:

- **Edit scope:** change the account, month, or timezone and update the preview. Comparison previews also support moving to earlier or later months before saving.
- **Control included transactions:** supported expense views provide independent **Include transfers** and **Include excluded transactions** switches. Transfers count outgoing amounts only; an outgoing transfer marked as excluded requires both switches enabled.
- **Use guided pickers:** select a month from a grid, search accounts when five or more are available, and search timezones or use the device timezone.
- **Inspect a design:** expand its preview and switch between the chart and underlying values without saving or changing the selected design.
- **Save or cancel:** save one private widget and add it to Overview, or cancel without creating a widget. Retrying a save does not create duplicates.
- **Open the saved result:** after successful saving and placement, **View widget** opens the saved widget directly. If dashboard placement fails after cloud saving succeeds, the saved definition remains available and placement can be retried.

Yiting Gao's [#9107](https://github.com/cheapreats/ce/pull/9107) adds the guided pickers, expanded previews, and clearer recovery feedback. Account search preserves the proposed selection even when filtering hides it. Month entry accepts `YYYY-MM` or `YYYYMM`; timezones show current UTC offsets and retain manual entry. Picker changes apply only on **Done**; **Cancel** discards them. Expanded previews reuse the validated snapshot, retain signed amounts and separate currencies, and offer **Back to designs** without selecting or saving a widget. Compact sheets and keyboard-aware actions keep controls reachable.

#### Save, reopen, and refresh

**User story:** As a Savi user, I want to reopen a saved widget so I can reuse it without repeating my request.

The backend stores the private native definition, including its component tree and financial query plan, separately from refreshed data. The app records dashboard placement on the device. Reopening and refreshing use the stored definition without a generation call. If cloud saving succeeds but dashboard placement fails, the app preserves the saved design and supports retrying placement.

#### Organize the dashboard

**User story:** As a Savi user, I want to choose which widgets appear on Overview so useful information is easy to reach.

The widget library connects built-in and saved entries to Overview visibility preferences. Initial saving adds the widget to Overview; hiding it preserves its cloud definition. Dashboard placement is device-local and scoped to the profile, rather than a replacement for cloud storage.

#### Find widgets and restore a library view

**User story:** As a Savi user, I want to narrow and sort my widget library so I can find visible or saved-for-later widgets without rearranging Overview.

Yifei Yang's #9084 extends the existing library with independent placement and type filters, combined search/date criteria, contextual counts, removable chips, and five stable sorting modes: Dashboard order, Name A–Z, Name Z–A, Newest created, and Recently updated. Search matches all supplied literal words, ignoring case and Latin accents. Sorting changes the library presentation, not dashboard order or visibility.

Type, placement, and sort are restored locally per signed-in user and personal profile. Search text, dates, widget/account IDs, and financial values are excluded from the preference record. Pending or partial loading is visible; late reads cannot replace a newer user selection, and old-profile responses cannot change the active view. Storage errors preserve the current view and offer **Retry view settings**.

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

#### Track a budget or forecast spending

**User story:** As a Savi user, I want to compare spending with my saved budget or estimate next month's spending so I can review my spending plan in a reusable view.

The budget increment in #8883 adds monthly budget progress, category budget progress, and next-month spending forecasts. Monthly progress uses the saved personal Spend Limit and authorized posted spending. Category progress compares saved expense plans with spending, labels unbudgeted amounts, and keeps overlapping group/child caps separate. A next-month forecast uses the last three complete months of posted transactions and compares the original estimate with actual spending after month-end.

The user confirms the requested goal, month, and timezone before generating a supported preview. Budget views offer Bar, Donut, and Line presentations with shared financial snapshots. Editing preserves the saved widget's identity and Overview placement; cancellation leaves the old definition unchanged. Missing limits or unavailable conversion are explicit, and forecasts are estimates rather than guaranteed outcomes.

#### Create a custom Transactions view

**User story:** As a Savi user, I want to describe how to organize my transactions so I can inspect relevant activity without rebuilding filters each time.

The user can combine owned accounts, a supported date range, search or category filters, category/merchant grouping, comparison periods, and a supported formula. The preview shows the resulting summary and scope. **Apply to Transactions** activates and saves the view, reusing an identical saved view when available. Saved views appear in a carousel and support grouping, details, renaming, and deletion. Relative periods advance when reopened; fixed periods retain their dates.

Cancelling before Apply leaves Transactions unchanged. If saving fails after applying, the app distinguishes the active view from its saved state. Oversized queries ask the user to narrow the scope.

#### Customize Wallet account fields

**User story:** As a Savi user, I want relevant account details visible on Wallet cards so I can check them without opening each account.

Ask Savi prepares a proposal for one account using the requested supported fields. The user confirms the account, reviews a native Wallet preview, and chooses **Show on Wallet**. The catalog covers rates, credit limits and utilization, loan terms and payments, statement/payment days, and applicable dates. Missing or inapplicable fields are not fabricated. Owners can change the displayed fields; collaborators can see the owner's selection. Fields can be hidden from Wallet with Undo.

#### Sync and manage personal Wallet folders

**User story:** As a Savi user, I want my personal Wallet grouping to follow me across devices, and I want to confirm a folder removal before it changes my Wallet.

These are three separate implementations: layout synchronization (#8468), read-only Ask Savi folder access (#8896), and confirmed folder changes (#9046). On a compatible, enabled build, sync downloads the server layout before uploading changed folders or account order. It runs on sign-in/start, foregrounding, opening Wallet, reconnecting, and after edits. Collapsed state remains local; Business and household Wallet views do not participate.

Folder changes require the user's own personal chat, both folder flags, and a client supporting the confirmation card. Removing one folder or all folders leaves accounts, balances, and transactions intact. Undo is available only while the card remains open and its resulting folder state has not changed. A reopened chat shows the recorded result without replaying the action. Creating/renaming folders and moving accounts remain Wallet operations.

An offline edit stays on the device until reconnection. If another device saved first, the server revision wins and the app asks the user to make their change again. First-sync selection and production rollout still require partner decisions, recorded in the [handoff notes](deliverables/D5-handoff.md#integration-and-release-work).

#### Design an app theme

**User story:** As a Savi user, I want to describe an app appearance and try it before saving so I can personalize Savi comfortably.

Ask Savi proposes a named theme with supported colors, roundness, and text-size presets. The user can edit colors and select **Try it** without saving. **Keep** saves the custom theme to the signed-in account; **Revert** restores the previous appearance. Settings can select or remove the saved theme. Validation checks supported properties and specified contrast pairs; this feature customizes theme tokens rather than generating arbitrary screen layouts.

### Scope and Remaining Work

The original MVP remains the baseline for the widget lifecycle. Phase 2 adds the capabilities above beyond that original scope; it does not make every conceivable natural-language request executable. Calculations use approved operations and inputs, custom Transactions views have bounded dates and query sizes, and Wallet proposals target one account. The original monthly-widget selector remains single-account even when several choices are listed.

Calculation version 1 uses a single supported currency with two minor-unit digits and does not perform currency conversion. Theme changes affect components that consume the supported theme tokens; they do not replace every fixed style in the app. Reusable design sharing and arbitrary user-generated executable code are outside the walkthroughs documented here.

**Natural-language flexibility:** The current flow works most reliably when users explicitly describe the financial view, account, and period. Short or ambiguous requests may require rephrasing or further clarification.

An improvement goal is to support less structured prompts, retain relevant context across follow-up messages, and ask targeted questions only for missing details. Users should still review and confirm the interpreted scope before generating a preview.

## Instructions

### Access the System

The features run inside the Savi Finance mobile app. This course repository holds documentation; application source and some supporting links require membership in the partner's private [CE repository](https://github.com/cheapreats/ce).

**Partner/user route:** Use Savi's existing application and sign in to your authorized account. Savi deploys the final team changes after its scheduled PR merges. Official installation entry points are:

| Platform | Official installation entry |
| --- | --- |
| iOS / iPadOS — Canada | [Savi Finance on the Canadian App Store](https://apps.apple.com/ca/app/savi-finance/id1672669909) |
| iOS / iPadOS — United States | [Savi Finance on the US App Store](https://apps.apple.com/us/app/savi-finance/id1672669909) |
| Android | [Savi Finance on Google Play](https://play.google.com/store/apps/details?id=com.centro.savi) |

These are the storefronts linked by Savi's website configuration and checked against the public listings. Savi manages distribution, account access, subscription entitlements, and rollout. A production installation exposes the features included in that release and enabled for that account; the links do not certify that the open PRs below are released. Ask Savi can show a Pro upsell when the account lacks the required entitlement.

**Developer/reviewer route:** If you need an open feature, use its [version notes](deliverables/D5-handoff.md#version-notes) and the [developer setup](docs/developer-handoff.md#first-start). Build the client locally or obtain a compatible internal client from the partner's [development-client page](https://github.com/cheapreats/ce/blob/main/sba-mobile/development-client.md). The published iOS client is a native development shell: it needs Metro and a matching API; it is not a standalone D5 application. Android can be built using the documented local setup.

Before following a walkthrough:

1. Confirm the selected build includes that feature using the tables above. For an open PR, run the API and mobile bundle from the same snapshot.
2. Sign in to the intended account and profile. Use a personal profile for calculations and Wallet layout/folder workflows; ensure Ask Savi access is enabled for the authorized test account.
3. For development, use the partner's [test-account setup](https://github.com/cheapreats/ce/blob/main/sba-mobile/e2e/README.md) and synthetic sample data. Credentials remain in approved private configuration. Private-repository access or account provisioning is handled by Savi, rather than requiring an original student contributor.
4. Confirm accounts, currency, timezone, and the dates containing sample transactions. Theme generation needs `app_theme_generation`; personal Wallet sync needs `wallet_layout_sync`; chat folder changes additionally need `ask_savi_folder_changes` and a compatible card renderer.
5. Follow the relevant walkthrough and compare its expected result. If a feature is missing, consult [recovery](#recovery-and-data-management) before changing data or retrying a save.

Delivery uses Savi's existing application, environment configuration, and automatic deployment after merge. Before integration, the feature snapshots support development/review. The team-designated integrated demo snapshot and its actual validation results are recorded below; Savi's eventual deployment will identify its own merged revision. Deployment and configuration remain with Savi's existing maintainers.

### User Walkthrough

Use synthetic accounts with income, expenses, refunds, and transfers, plus an account or period without eligible transactions. Choose dates that actually contain the fixture data; relative prompts such as "last month" move with the calendar. The examples below require the corresponding merged or open-feature snapshot; account names, currency, and periods should match the test data.

For a more predictable walkthrough, specify the financial view, account, and period—for example, “Compare November 2026 spending with the previous month for my Checking Account.” Broader requests may require clarification.

### Create a financial view

1. Open **Ask Savi** and enter a request such as "Show my monthly expenses by category."
2. Confirm an account, month, and timezone. Review the transfer and excluded-transaction switches; use **Filter details** for their rules.
3. With #9107 included, use account search when five or more accounts are available, the month grid, and timezone search or the device shortcut. Try **Cancel** to retain the old scope, then **Done** to apply a deliberate change.
4. Generate the preview and check its scope, labels, and amounts. For category spending, browse the Bar, Donut, and daily Line designs.
5. On the #9107 client, expand a design, switch between **Preview** and **Values**, then choose **Back to designs**. Check that the selected design is preserved and nothing has been saved.
6. Use **Edit** to change scope before saving, or cancel to leave the preview unsaved.
7. Choose a design and save it to the dashboard. Use **View widget** to locate the saved result.

**Expected result:** One private definition is saved and appears on Overview. The selected monthly comparison uses that month and the previous calendar month. Empty data and failed retrieval are distinguished from valid zero spending.

### Reopen and organize widgets

1. Open **Overview → Customize Widgets** and locate a saved widget using search or type/date filters.
2. With #9084 included, choose **On Overview** or **Saved for later**, combine the other criteria, inspect contextual counts, and select a sorting mode.
3. Remove one active chip to clear that criterion. For empty results, **Show other widgets** clears placement only; **Reset view** clears the complete view's filters and sorting.
4. Open a saved native widget and refresh its data without generating another design. Show or hide it, then return to Overview to check the result.
5. On the #9084 client, reopen the library under the same personal profile to restore type, placement, and sort. Switch profiles and confirm the view settings stay separate; search text and dates are not restored.

**Expected result:** Hiding preserves the saved definition. Library sorting does not reorder Overview or trigger a financial refetch. Reopening uses the saved scope and current permissions. Library selectors, device placement, and cloud definitions retain separate storage responsibilities. The #9084 steps require its feature snapshot until it is added to the combined application.

### Refine or remove a widget

1. Open a saved native widget and request a supported presentation change.
2. Compare Before/After, then Apply or Discard. Use Undo/Redo to inspect accepted revisions.
3. Ask a question about its figures, or browse earlier months on a supported monthly widget. Return to the saved month before editing its design.
4. To remove a widget, open its removal menu. First cancel to check that it remains available, then confirm and check the library and dashboard. Use undo if offered.

**Expected result:** Unaccepted previews do not replace the saved definition. Design refinement preserves financial scope; browsing does not save a different month. Removal affects the selected widget, not imported copies.

### Create and reuse a custom calculation

1. Ask for a calculation such as "Show my spending plus transfers into savings." Explicitly select the month containing the sample transactions when asked.
2. Answer clarification questions and confirm the exact accounts, period, timezone, and currency.
3. Review the formula, labeled result, and available source details before saving.
4. Save the calculation, reopen it from saved calculations or Overview, and refresh it.
5. Edit its account or date scope, preview the result, then save or cancel the edit.

**Expected result:** The backend computes the result from authorized data. A saved scope edit retains the widget's identity and dashboard placement; cancellation preserves the previous definition. Refreshing does not ask the model to rebuild the formula.

### Track a budget or forecast spending

1. Use the budget-capable final PR snapshot, with a saved personal Spend Limit or category expense plan and known posted transactions.
2. Ask to show monthly budget progress, category budget progress, or next-month spending. Confirm the intended goal, month, and timezone.
3. For a budget view, compare Bar, Donut, and Line previews and review the limit, spending, remaining amount/overage, and any unbudgeted spending.
4. Save the widget, reopen/refresh it, and check Overview. Edit its scope, first Cancel and then save a deliberate change.
5. For a forecast, review its historical period and estimate; after the target month closes, compare the saved estimate with actual spending.

**Expected result:** Shared budget presentations use consistent financial data. Scope edits retain the widget ID and placement. A missing budget or unsupported conversion produces an explicit state. Deleting the widget preserves transactions, limits, and expense plans.

### Create a custom Transactions view

1. Explicitly ask for a Transactions view, for example "Create a Transactions view of last month's restaurant expenses grouped by merchant."
2. Review accounts, dates, filters, grouping, and any comparison or formula in the preview and Details sheet.
3. Choose **Apply to Transactions**, then open Transactions and select the saved view in the carousel.
4. Open a group to inspect its transactions. Change the view and save changes or save as a new view when needed.

**Expected result:** The summary, grouping, and transaction list use the selected scope. Undo clears the active custom view and removes only a saved view newly created by that Apply. It preserves an existing identical saved view and does not restore a previously active view.

### Personalize the Wallet

On the Wallet-fields snapshot:

1. Ask to show an applicable field, such as the saved interest rate on a savings account.
2. Confirm the account, review the Wallet preview, and choose **Show on Wallet**. Open Wallet to check the field.
3. Ask to remove the field, confirm the account, and review the preview before choosing **Remove from Wallet**. Use Undo while offered.

**Expected result:** Preferences are saved on the account, and changing them requires ownership. Missing or inapplicable values produce an explanation rather than a fabricated rate. This does not edit the underlying financial value.

On the enabled personal Wallet sync/folder snapshot:

1. Open the same authorized personal account on two compatible test clients. Change folders or account order on one, then open Wallet on the other.
2. For read access, ask "What Wallet folders do I have?" after the layout has synced.
3. For removal, use your own Ask Savi chat and ask "Remove my Travel folder" or "Remove all my account folders." Review the named folders and the accounts that will remain, then confirm on the card.
4. Check Wallet and use **Undo** before closing the card. After closing/reopening the chat, verify that the previous action is displayed without offering to execute it again.

**Expected result:** Enabled sync propagates folder/order edits. Removal changes grouping, leaving financial records intact. An intervening edit prevents stale Undo; concurrent saves can require making a local change again. These are open-PR workflows, not currently documented production features.

**Known chat limitation:** The folder PRs report that shared Ask Savi reply filtering can replace folder summaries or refusal reasons with a generic sentence. If the expected card does not appear, no removal should be assumed. Check the flags/client/profile and the [tracked integration issue](deliverables/D5-handoff.md#integration-and-release-work); do not repeatedly confirm an unseen action.

### Try and save a theme

1. Ask for a theme in Ask Savi, or open **Account → Theme → Create a theme with Ask Savi**.
2. Review the proposal and adjust its supported colors.
3. Choose **Try it**, inspect the app, then **Revert** to check that the previous theme returns.
4. Try the theme again and choose **Keep**. Use theme settings to select or remove the saved theme.

**Expected result:** Trying a theme is temporary; keeping it saves the account's custom theme. A failed save leaves the trial available rather than claiming success.

### Product Polish and Robustness

| Rubric focus | Concrete user-facing behavior | Implementation reference |
| --- | --- | --- |
| User experience | Confirm scope and compare previews before saving; narrow the library with combined criteria, contextual counts, and stable sorting; use explicit Save/Cancel, Apply/Discard, and Try/Keep/Revert choices. Feedback distinguishes a temporary preview from a saved change. | [Design/confirmation #6598](https://github.com/cheapreats/ce/pull/6598), [#8394](https://github.com/cheapreats/ce/pull/8394), [library #6586](https://github.com/cheapreats/ce/pull/6586), [library discovery #9084](https://github.com/cheapreats/ce/pull/9084), [themes #7727](https://github.com/cheapreats/ce/pull/7727) |
| Responsiveness | Reopening a saved native widget refreshes its values without another AI generation. Library filtering/sorting uses already-loaded entries without another API/AI call. Transactions summary cards keep a stable loading/result height and reuse cached nearby results. Loading, empty, and failed states remain distinct. | [Saved-widget refresh #6586](https://github.com/cheapreats/ce/pull/6586), [Transactions #8481](https://github.com/cheapreats/ce/pull/8481) |
| Error handling and robustness | Offer operation-specific retry; preserve a cloud-saved widget if initial dashboard placement fails; reject stale revision writes and unauthorized scopes; clear stale profile data; offer Undo only where the current state permits it. | [Save/recovery #6598](https://github.com/cheapreats/ce/pull/6598), [refinement #6736](https://github.com/cheapreats/ce/pull/6736), [Wallet sync #8468](https://github.com/cheapreats/ce/pull/8468), [folder changes #9046](https://github.com/cheapreats/ce/pull/9046) |
| Widget setup and preview usability | Searchable account selection, a month grid, searchable timezones with a device shortcut, compact sheets, and keyboard-aware actions simplify setup. Expanded chart/value previews reuse existing data without a new model call. Save feedback distinguishes an unconfirmed save from failed dashboard placement. | [Widget setup and preview #9107 — Yiting Gao](https://github.com/cheapreats/ce/pull/9107) |

These are the implemented interactions to demonstrate in the final user flow. The validation section records what was actually executed; it supplies no measured response-time benchmark. The recovery table below explains what a user should do when a request, save, refresh, or synchronization fails.

### Recovery and Data Management

| What you see | What to do | Expected safe outcome |
| --- | --- | --- |
| Ask Savi opens a Pro screen or a feature is absent | Check the account's entitlement, installed version, profile, and rollout with Savi. For open features, use the documented development snapshot. | No promise that updating production alone enables an unmerged feature. |
| Loading, generation, or refresh fails | Check connectivity and the displayed error; retry that operation. Developers should check API health and server-side model configuration. | A failed refresh is not a zero balance. Reopen and reauthorize before trusting previous figures. |
| A preview has no eligible transactions | Check dates, account, timezone, transfers, and excluded-transaction filters against the sample data. | A genuine empty result is distinguished from retrieval failure. |
| A calculation is unsupported or ambiguous | Clarify its meaning and confirm the exact scope. Use a supported same-currency operation; correct missing data or a zero denominator. | No arbitrary code or invented financial values are executed. |
| Save or revision conflict | Reopen the current saved definition before applying the intended change again. If saving succeeded but Overview placement failed, reopen from the library and retry placement. | The existing identity and revision are preserved; avoid creating duplicate copies as a recovery step. |
| Save is not confirmed (#9107) | Retry the same selection through the existing save action. Follow any sign-in or account-access instruction first. | The retry checks the existing save without creating another widget. If the message confirms that saving succeeded and only placement failed, retry placement instead. |
| A Wallet field is unavailable | Check that the account has that applicable saved value and that you own it. Edit account details through the standard account flow if needed. | A display preference does not fabricate or change the source value. |
| Wallet changed on another device | Let sync apply the current server layout, then make the intended folder/order change again. Offline edits remain local pending reconnection. | The revision conflict is visible; an unsaved local edit is not silently claimed as synchronized. |
| Library results are empty or view settings fail to restore | Remove a criterion, use Show other widgets to clear placement, or Reset view to clear filters/sort. Retry view settings when offered after a storage error. | In-session selectors remain usable; missing/loading data is not presented as a complete zero count. These controls belong to #9084. |
| A theme fails to save | Keep or revert the trial deliberately, then retry saving when connectivity returns. | Trial appearance and saved account theme remain distinct. |

Use **Customize Widgets** to hide a widget when you only want to remove it from Overview. Hiding preserves its saved definition; use its removal action when you intend to remove the entry. Show/hide and Overview placement are profile-scoped device preferences, so reinstalling is not a recovery method for them. Saved native definitions remain on the server, subject to account access.

Manage a kept custom theme through **Account → Theme**. Folder actions alter grouping; they do not delete accounts or transactions. Undo duration and persistence differ by workflow: use the currently offered control, and do not treat a reopened chat as a permanent undo history. Native widgets discussed here are in-app Overview cards, separate from operating-system home-screen widgets.

For unresolved application/account problems, use [Savi Contact Support](https://financesavi.com/contact), which also lists `hello@financesavi.com`. Repository/environment access remains with Savi's administrators. Include the app version, environment, profile type, steps, time, and error text; a maintainer can collect a request identifier when available. Share account credentials and financial evidence only through Savi's approved private channels. The original students are recorded for contribution history, rather than required for routine operation.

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

Use Git/GitHub access to CE, **Node.js 24** (the current mobile CI version) and npm, Docker, and Bazelisk. The inspected main snapshot pins **Bazel 9.0.0**, **Expo SDK 57**, and **React Native 0.86.3**. Each feature snapshot's lockfiles and toolchain files remain authoritative. Bazel manages backend dependencies/toolchains; use its workflow rather than a system Go installation to build the services.

iOS requires macOS and Xcode with the selected SDK/simulator; Android requires the Android SDK, emulator/device, and its native build prerequisites. Savi's app uses native modules absent from Expo Go, so install or build a compatible **development client**.

### Local Setup

Follow [First start](docs/developer-handoff.md#first-start) for the ordered commands and checkpoints:

1. Clone CE and select a snapshot from the [version notes](deliverables/D5-handoff.md#version-notes). Use that checkout for both API and mobile code. Do not combine open feature branches without resolving dependencies and retesting.
2. Install root tooling with `npm ci`, start Docker, and run `make check-deps`. Start the backend with `make dev-up` in a dedicated terminal; in another terminal run `make dev-status`.
3. Install the independent mobile dependencies with `npm ci` from `sba-mobile/`.
4. Configure local OAuth/RPC using `make dev-mobile` from the CE root and trust the checkout's local CA on the selected simulator/device using the partner's device guide. The app otherwise defaults to production. Restart Metro after endpoint changes.
5. Build the development client with `npm run ios` or `npm run android` from `sba-mobile/`. For a compatible installed client, run `npx expo start --dev-client --clear`.
6. Use the private repository's authorized test-account setup, prepare synthetic data, and verify the walkthrough's expected results. Configure server-side model access for natural-language requests and the relevant feature flags/capabilities.

The developer guide covers alternate ports, HTTPS sign-in, native compatibility, model configuration, targeted tests, and teardown. Provider keys stay on the server; `EXPO_PUBLIC_*` values are bundled into the client and must contain no secrets.

### External Dependencies and Third-Party Software

The mobile app uses React Native, Expo, Styled Components, native rendering components, and local storage packages. Backend services use external Go modules and the shared OpenRouter client. Frontend dependencies are tracked in project manifests and lockfiles; backend dependencies are tracked in the Go module and Bazel configuration. Third-party dependencies remain subject to their respective licenses.

Model use differs by workflow. Calculation planning sends the user's request, clarifications, and schema instructions rather than backend-fetched financial inputs. Saved-widget questions and refinement can include the widget's authorized figures in the model request. Financial calculation results are computed by backend code; model-written explanations should still be checked against the displayed data.

### Architecture

- **Mobile:** Native React Native components display confirmation, preview, editing, and saved-result states. Client services validate response contracts and guard against stale responses after profile changes.
- **Backend:** Go JSON-RPC handlers authenticate callers, validate scopes and definitions, read authorized financial data, and persist accepted changes.
- **AI integration:** Ask Savi routes requests to bounded tools. Models interpret intent and propose structured definitions; financial authorization is enforced independently by backend code.
- **Widget contract:** An artifact contains the native component tree, a plan describes required financial bindings, and a snapshot contains values for those bindings. The renderer accepts supported components rather than executing generated application code.
- **Calculation contract:** A versioned plan describes approved inputs and expression operations. The Go backend evaluates it with exact rational arithmetic and explicit rounding. The mobile app checks the returned plan hash and renders typed results; it does not execute financial formulas on the device.
- **Custom interfaces:** Transactions views extend saved-filter contracts, Wallet fields extend account preferences, Wallet folder changes update native grouping preferences, the layout-sync feature persists supported personal layout fields, and themes use validated theme tokens. Each workflow reuses the relevant native screen instead of replacing the app with generated screens.

| Stored content | Persistence and ownership |
| --- | --- |
| Native widgets and calculations | Private backend definitions with revision checks; refreshed data is separate from the definition. |
| Library view preferences (#9084) | Device-local type, placement, and sort, keyed by user and personal profile. Search text/dates and financial values are not stored; changing library sorting does not write dashboard placement. |
| Dashboard placement | Device-local, profile-scoped preferences and recoverable initial placement. |
| Custom Transactions views | Existing saved-filter documents with an additional validated view definition. |
| Wallet fields | Account-level `walletFields` preferences; changing them requires ownership. |
| Custom theme | One backend custom-theme record per authenticated Identity, shared across its profiles. Built-in theme choice is device-local. |
| Account folders and order | Device-local without the sync feature. The enabled #8468 snapshot stores a personal Identity/profile layout in `accountlayouts` with revisions; collapsed state remains local. Confirmed #9046 folder changes use that sync path and do not delete financial records. |

See the [widget architecture and contracts](https://github.com/cheapreats/ce/tree/main/docs/ai-widgets/US-03), [calculation design](https://github.com/cheapreats/ce/blob/9f6390c1c87736b5c65497a1bf9268cdf0dcb5a0/docs/ai-widgets/custom-financial-calculations.md), and [theme documentation](https://github.com/cheapreats/ce/blob/main/sba-mobile/theme/README.md) for implementation details.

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
| Widget setup and preview (#9107) | Account search/selection, month/timezone validation, Cancel/Done, nested-sheet focus, read-only chart/Values, separate currencies, and safe save feedback. `WidgetAccountPicker.spec.tsx`, `WidgetMonthPicker.spec.tsx`, `WidgetTimezonePicker.spec.tsx`, `WidgetPreviewSheet.spec.tsx`, `WidgetPreviewValues.spec.tsx`, and `widgetFeedback.spec.ts`. |
| Budgets and forecasts | Intent clarification, consistent presentation snapshots, saved editing, limits/missing data, payer shares, refunds, ownership, and forecast evidence. `budgetWidget.spec.ts`, `categoryBudget.spec.ts`, `budgetInvariants.spec.ts`, and budget/forecast RPC definitions in #8883. |
| Library discovery (#9084) | Combined criteria/counts, stable sorting, empty-result recovery, scoped preference restore/save, profile races, and storage errors. `widgetLibraryView.spec.ts`, `useWidgetLibraryPreferences.spec.ts`, `widgetLibraryPreferences.spec.ts`, and `widgetLibraryPreferenceService.spec.ts`. |
| Custom calculations | Exact arithmetic, invalid operands, ownership, rate limits, plan-hash validation, revisions, and refresh. `sf1/widgettree/calculation_test.go`, `manage_ai_widgets/calculation_security_test.go`, `customCalculationService.spec.ts`, and `customCalculation-rpc.hermetic.ts`. |
| Custom Transactions views | Apply/save/Undo, grouping, bounded queries, currency-separated summaries, saved-view compatibility, and profile-switch races. `CustomViewPreviewCard.spec.tsx`, saved-filter handler tests, and `listTransactions-custom-view-rpc.hermetic.ts`. |
| Wallet fields | Explicit confirmation, missing/inapplicable values, owner-only updates, and show/remove/Undo. `AccountFieldWidgetChatCard.spec.tsx`, `WalletFieldPreview.spec.tsx`, and `updateAccount-walletFields-rpc.hermetic.ts`. |
| Personal Wallet layout and folders | Sync lifecycle, offline/concurrent saves, profile isolation, and confirmed removal. `AccountLayoutSyncAgent.spec.tsx`, `accountLayoutSync.spec.ts`, `accountLayout-rpc.hermetic.ts`, and the folder card tests in #9046. |
| Theme customization | Theme validation, trial/Keep/Revert, account persistence, and older-client capability handling. `theme/customTheme.spec.ts`, `components/theme/accountTheme.spec.ts`, and `appTheme-rpc.hermetic.ts`. |
| Saved-widget refinement | Scope preservation, proposal validation, stale revisions, Apply/Undo/Redo, and retry behavior. `widgetRefinementService.spec.ts`, `widgetRefinementSlice.spec.ts`, and `refineAiWidget-rpc.hermetic.ts`. |

Feature PRs also record simulator walkthroughs and screenshots for preview, confirmation, saving, reopening, and reversible changes. Coverage is feature- and platform-specific. Deterministic fixtures test repeatable UI/data paths; a natural-language walkthrough additionally exercises model interpretation. Use sample data for both, and keep credentials and financial details out of published evidence.

### Final Delivery Validation

The team-selected **`demo/all-unmerged` integrated snapshot** is the target for combined verification. Its exact revision is pinned in the [version notes](deliverables/D5-handoff.md#version-notes). On December 7, 2026 (Toronto), two existing self-hosted workflows were dispatched against that same commit: [CI Main](https://github.com/cheapreats/ce/actions/runs/47942168699) and [Hermetic Tests](https://github.com/cheapreats/ce/actions/runs/47942174272). These are validation runs; no production deployment was triggered.

#### Integrated snapshot results

| Check | Actual result | Evidence / interpretation |
| --- | --- | --- |
| Source coverage of tested snapshot | 10/10 originally captured PR heads are ancestors; current #9084 and #9107 are not included. | Existing results cover that earlier combined source. The library extension and setup/preview improvements need integration and a new combined check. |
| RPC access catalog | Passed: 558 security declarations verified. | Local `node scripts/access-catalog/generate.mjs --check` on the integrated checkout. |
| Mobile TypeScript | Failed: checker reports 15 new diagnostics against its baseline. | [TypeScript job](https://github.com/cheapreats/ce/actions/runs/47942168699/job/147058915006); includes the `ACCOUNT_FIELDS` presentation mapping, account-field catalog typing, navigation/test mocks, and folder/sync types. |
| Mobile lint | Failed: 4 errors; 4,340 warnings reported. | [Mobile validation job](https://github.com/cheapreats/ce/actions/runs/47942168699/job/147058914951); import ordering, hook dependencies, and the `BudgetEditService.ts` filename. |
| Mobile Jest and receipt-date regression | Not run: both steps were skipped after lint failed. | A completed validation job is not a Jest pass; feature-level results below remain separate evidence. |
| Backend build | Passed | [Bazel build/test job](https://github.com/cheapreats/ce/actions/runs/47942168699/job/147058914779). |
| Backend tests | Failed | 1,056/1,060 Bazel test targets passed; 4 failed. Later Lobby checks were skipped. See the diagnostic notes for all four failures. |
| RPC API / batch-worker build | Passed | [Integration service build](https://github.com/cheapreats/ce/actions/runs/47942174272/job/147059720122) on the same pinned source. |
| Standalone MongoDB checks | OAuth: Passed; split lifecycle regressions: Passed; ledger pipelines: Failed | [OAuth, split-lifecycle, and ledger checks](https://github.com/cheapreats/ce/actions/runs/47942174272/job/147059720122) use isolated test state. |
| RPC hermetic integration | Not run | [Isolated API/MongoDB/Redis integration job](https://github.com/cheapreats/ce/actions/runs/47942174272/job/147059720122); Full suite skipped after the ledger preflight failed: 12/13 Bazel targets passed, with two calculation-details assertions failing in the remaining target. |
| Normal-app device walkthrough | Not rerun during this check. | The branch author records an earlier API build and Android app launch; the D5 video will be uploaded separately. |

**Overall: the integrated snapshot is not a passing release check.** The observed mobile type/lint failures remain, and skipped tests are explicitly unverified. Use the [diagnostic notes](deliverables/D5-handoff.md#integrated-snapshot-diagnostics) and linked jobs for the next fixes. These results certify only what ran at the pinned demo snapshot and do not cover the added #9084 or #9107 implementations. Savi's eventual main merges and deployment have their own revision.

#### Feature-level evidence

The table below retains the December 7 pre-integration capture and the separately added #9084/#9107 captures. Functional results are author-reported at the revisions identified inside each PR; carried-forward or earlier results are labeled. Its CI column describes those individual PR heads, rather than the integrated snapshot tested above.

| Delivery area | Recorded functional validation | CI observed at the captured PR head |
| --- | --- | --- |
| Merged widget, selection, library, removal, and theme baseline | Historical walkthrough/test evidence is retained in the [D4 record](deliverables/D4-verification.md). | Included in the combined regression still to be recorded after integration. |
| Library discovery — Yifei [#9084](https://github.com/cheapreats/ce/pull/9084#verification) | PR reports 227 tests across 10 suites passed; changed-file lint: 0 errors, 9 existing warnings. Its typecheck reports one diagnostic reproduced on the unchanged base. | Captured metadata rerun was in progress; [a previous same-head Required Checks run failed](https://github.com/cheapreats/ce/actions/runs/47947593581/job/147083118072). No completed green aggregate is claimed. This code is outside the tested demo snapshot. |
| Widget setup / preview — Yiting [#9107](https://github.com/cheapreats/ce/pull/9107#verification) | Current PR reports 507 tests across 35 suites passed, TypeScript with 0 diagnostics, and presubmit 26/26 groups passed. Android API 37 Light Mode walkthrough uses synthetic data; iOS, Dark Mode and live natural-language handling remain unverified. Earlier full-suite and save/reopen evidence is labeled historical in the PR. | [PR policy failed](https://github.com/cheapreats/ce/actions/runs/47975358246/job/147171788277) and [Required Checks failed](https://github.com/cheapreats/ce/actions/runs/47975358246/job/147179085236); application/hermetic jobs skipped. Local reports do not establish a complete CI pass or combined-snapshot coverage. |
| Calculations / security [#8185](https://github.com/cheapreats/ce/pull/8185#verification) | PR reports 164/164 restoration mobile tests and 8/8 Go targets passing; focused calculation RPC evidence is also recorded. | [Mobile tests passed](https://github.com/cheapreats/ce/actions/runs/47470139717/job/145530120398); [mobile validation failed](https://github.com/cheapreats/ce/actions/runs/47470139717/job/145530120422); backend/hermetic jobs skipped. |
| Budgets / forecasts [#8883](https://github.com/cheapreats/ce/pull/8883#verification) | Carried-forward source evidence: 32/32 real-model intent cases, 196/196 mobile tests, 6/6 Go targets, and 2/2 budget RPC workflows passed. | [Static gates failed](https://github.com/cheapreats/ce/actions/runs/47419321476/job/145343773536) and [Required Checks failed](https://github.com/cheapreats/ce/actions/runs/47419321476/job/145354665552); hermetic job skipped. |
| Transactions [#8481](https://github.com/cheapreats/ce/pull/8481#verification) | PR reports 15/15 Go targets passed; local hermetic run: 493 passed, 1 failed, 1 skipped; related Jest run: 7,670 passed, 3 failed. | [Mobile tests passed](https://github.com/cheapreats/ce/actions/runs/47530197453/job/145711204662); [mobile validation failed](https://github.com/cheapreats/ce/actions/runs/47530197453/job/145711204721); backend/hermetic jobs skipped. |
| Refinement / Undo [#6736](https://github.com/cheapreats/ce/pull/6736#verification) | PR records real-model conversations, device walkthroughs, and passing focused RPC checks on earlier revisions. Its earlier 361/361 hermetic CI result is historical. | [Mobile tests failed](https://github.com/cheapreats/ce/actions/runs/47735773334/job/146366374242) and [mobile validation failed](https://github.com/cheapreats/ce/actions/runs/47735773334/job/146366374179); latest [Required Checks failed](https://github.com/cheapreats/ce/actions/runs/47736774599/job/146417515290); hermetic skipped. |
| Saved-plan authorization [#8535](https://github.com/cheapreats/ce/pull/8535#verification) | PR reports 13/13 widget RPC scenarios passed; presubmit passed 25/26 checks with a recorded cleanup-fixture failure. | No check runs returned for the captured head; remote execution is not confirmed here. |
| Wallet fields [#8326](https://github.com/cheapreats/ce/pull/8326#verification) | Android show/remove flows recorded in Light/Dark modes. Local unit/hermetic execution was not reported; iOS/device coverage remains unconfirmed. | No check runs returned for the captured head; remote execution is not confirmed here. |
| Wallet layout sync [#8468](https://github.com/cheapreats/ce/pull/8468#verification) | Local domain scenario passed 1/1 on the pre-rebase December 2 revision; Android captures cover synchronization and conflicts. | [Mobile tests passed](https://github.com/cheapreats/ce/actions/runs/47473858391/job/145541069391); [mobile validation failed](https://github.com/cheapreats/ce/actions/runs/47473858391/job/145541069340); latest [Required Checks failed](https://github.com/cheapreats/ce/actions/runs/47490849193/job/145591573610); hermetic skipped. |
| Folder reads [#8896](https://github.com/cheapreats/ce/pull/8896#verification) | PR defines access/profile/visibility tests; no local end-to-end chat result reported. | [Backend job passed](https://github.com/cheapreats/ce/actions/runs/47473867741/job/145539182771); [hermetic failed](https://github.com/cheapreats/ce/actions/runs/47473867741/job/145601373283) and [Required Checks failed](https://github.com/cheapreats/ce/actions/runs/47473867741/job/145612861239). |
| Confirmed folder changes [#9046](https://github.com/cheapreats/ce/pull/9046#verification) | December 6 Android captures show remove-one/remove-all and successful layout saves. Earlier manual Undo is reported; Light Mode and a fresh local automated run were not recorded. | Only a [successful secrets preflight](https://github.com/cheapreats/ce/actions/runs/47754183828/job/146413683071) was returned; application tests are not established by it. |
| Supporting hosted-MCP/trip tests [#7732](https://github.com/cheapreats/ce/pull/7732#verification) | PR reports an earlier hermetic run with 406/407 passing and one investment-performance assertion failure. | No check runs returned for the captured head; the older run is reported evidence, not a newly observed pass. |

The combined run above supersedes the earlier “awaiting combined verification” status. Individual historical passes do not override a failing integrated check. Follow the [developer commands](docs/developer-handoff.md#testing-and-verification) when verifying a fix, and record the tested revision with its result.

### Automated Testing and Review Evidence

The partner's existing CI infrastructure runs automated checks for our changes. The course repository holds the submission documents; the linked implementation evidence requires access to the private partner repository.

| Area | Evidence |
| --- | --- |
| Pull-request CI | [Required Checks](https://github.com/cheapreats/ce/blob/main/.github/workflows/required-checks.yaml) selects checks by changed paths. The [mobile and Go jobs](https://github.com/cheapreats/ce/blob/main/.github/workflows/ci_pr.yaml) run Jest, Bazel, type checks, lint, and build verification. |
| Backend integration | Hermetic scenarios in `smoke-tests/hermetic/definitions/` exercise authenticated RPCs, standalone MongoDB persistence, ownership, compatibility, and financial invariants using synthetic data. |
| Review and regression testing | Feature PRs document behavior and test coverage. Partner feedback drives follow-up UI and interaction regressions, including confirmation copy and account selection. |
| Infrastructure ownership | Savi manages the self-hosted runners, secrets, deployment services, and branch protections. We extend feature tests and use this infrastructure rather than claiming to have built the partner's CI platform. |

Run tests from the selected [handoff snapshot](deliverables/D5-handoff.md#version-notes); files for an open feature are not necessarily present on main. The [developer guide](docs/developer-handoff.md#testing-and-verification) provides focused mobile, Bazel, and hermetic commands, including the required stack environment for direct test-runner invocations.

For example, from `sba-mobile/` on the calculations or Transactions snapshot:

```bash
npm test -- --runInBand services/widgets/customCalculationService.spec.ts
```

For API behavior changes, run the affected Bazel targets and hermetic scenarios separately; a unit-test pass does not establish the authenticated persistence behavior. Follow CE's per-path verification rules and inspect required CI results at the same commit.

The [D4 test-version matrix](deliverables/D4-verification.md#test-version-matrix), [D4 version notes](deliverables/D4-verification.md#version-notes), and [D4 CI capture](deliverables/D4-verification.md#ci-results-for-the-submitted-revisions) describe those historical submissions. Current source/PR status is recorded in [D5 handoff notes](deliverables/D5-handoff.md); it does not relabel those earlier results as a new test run.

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

Savi automatically deploys merged CE changes through its existing pipeline and controls internal merge/release scheduling. Its staff already own Railway environments, runtime configuration/credentials, rollout flags, and Expo/EAS distribution. The team hands over the current final PR set and documentation within that established process.

| Area | Operational handoff |
| --- | --- |
| Local development | Docker dependencies, Go/Bazel services, and an Expo development client; use the same feature snapshot for API and bundle and verify `make dev-status`. |
| Railway configuration | `.railway/variables.json` declares per-service/environment values; main's configuration workflow reconciles them. Required secrets are provisioned privately and checked by secret preflight. See [configuration ownership](docs/developer-handoff.md#configuration-and-release-management). |
| Application runtime | Savi's existing pipeline deploys merged CE changes. Its maintainers use deployment status, service logs, health, and authenticated smoke tests to confirm the resulting runtime. |
| Mobile distribution | Savi manages distribution of the existing app, including the [iOS EAS workflow](https://github.com/cheapreats/ce/blob/main/.github/workflows/expo_build_ios.yaml), native runtime compatibility, and store/internal builds. Development clients use Metro during local development. |
| Recovery | Follow the partner's deployment history and [recovery procedure](docs/developer-handoff.md#diagnosis-and-recovery). Restore a compatible client/API pairing and check stored-definition compatibility before re-enabling a feature. |

The [production topology](https://github.com/cheapreats/ce/blob/main/docs/production-topology.md) identifies service responsibilities. The [production API health endpoint](https://api-v2.financesavi.com/healthz) checks availability, not the rollout of open PRs. The current combined snapshot has been checked in [Final Delivery Validation](#final-delivery-validation). Savi continues to own official merge/deployment scheduling and runtime health verification.

The successful D4 development/production configuration jobs and their limits remain in the [D4 deployment evidence](deliverables/D4-verification.md#deployment-evidence). They are retained as history, separate from current release verification.

### GitHub Actions Resource Policy

- This course repository has no Actions workflows in the reviewed revision. Application checks run in the partner repository; keep their usage separate when reporting the course organization's allowance.
- The pinned [CI workflow](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.github/workflows/ci_pr.yaml) uses explicit self-hosted runners, cancels superseded PR runs, and sets per-job timeouts (30–150 minutes by job). The [Required Checks workflow](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.github/workflows/required-checks.yaml) selects work by changed paths and has its own timeouts. These controls bound execution; self-hosting alone is not proof of compliance with the course's complete policy.
- Configuration applies serialize per environment without cancelling an in-flight apply. Do not trigger full test/build/deployment runs just to collect screenshots or make the documentation appear green.
- CI requests 90-day artifact retention, but the observed calculation job reports that the repository caps it to 7 days. Confirm the course's required retention and numeric usage cap against the original D3 policy; that policy text and a course billing/usage export are not included in the submission evidence. Compliance with the cap is therefore not claimed here.
- Before handover, the team must record the applicable D3 cap and remaining allowance, retain the relevant run links, and ensure required frontend/backend jobs pass on the submitted revision. See [CI evidence and gaps](deliverables/D4-verification.md#ci-results-for-the-submitted-revisions).

### Maintenance

Use the [developer handoff](docs/developer-handoff.md) for code ownership boundaries, service configuration, diagnostic commands, safe feature disablement, and the partner-managed rollback procedure. Savi's repository/environment administrators handle access, secrets, release approval, and distribution; the original feature authors remain documented in the D4 submission for historical context.

- Keep backend validators, client contracts, and native renderers aligned when extending calculations, views, or Wallet fields.
- Preserve older client payloads and stored definitions, and test compatibility alongside new behavior.
- Recheck authorization on refresh and clear profile-specific UI state on sign-out or profile changes.
- Diagnose services with `make dev-status`, health/log checks, and the partner's [operational playbooks](https://github.com/cheapreats/ce/tree/main/docs/infra_playbooks).
- Before release, follow the [integration order and known limitations](deliverables/D5-handoff.md#integration-and-release-work), then verify the complete user flow on the actual client/API pair.

## Coding Standards and Guidelines

Follow the existing Savi codebase conventions, use descriptive names, and keep changes focused. Format Go code with `gofmt` and use the frontend's configured formatting and linting tools. Validate generated definitions before rendering or evaluation, and document important API or configuration changes.

Keep UI behavior consistent with Savi components. Keep financial values backed by authorized queries, preserve supported contracts across the mobile/backend boundary, and add regression coverage when fixing defects. Comments and documentation should describe implemented behavior.

## Deliverable Documents

- [D5 handoff: implementation status, version notes, and partner delivery](deliverables/D5-handoff.md)
- [Developer handoff: setup, extension points, testing, and operations](docs/developer-handoff.md)
- [D4 submission: release, pull requests and owners](deliverables/D4.md)
- [D4 testing, CI/deployment evidence, and handover](deliverables/D4-verification.md)
- [D3 individual contributions](deliverables/D3/Individual_Contributions_Deliverable3.md)
- [D3 product evolution](deliverables/D3/product-evolution.md)
- [D2 individual contributions](deliverables/D2/Individual_Contributions_Deliverable2.md)
- [D2 review and retrospective](deliverables/D2/iteration-02-review.md)
- [D1 MVP specification](deliverables/D1/mvp.md)
- [D1 technical design](deliverables/D1/technical-design.md)
- [D1 implementation and validation plan](deliverables/D1/implementation-and-validation-plan.md)

The D1 documents record the original requirements and design. D2, D3 and D4 documents preserve the work and decisions for those deliverables. This README is updated for D5 handoff and distinguishes currently merged source from separately runnable open features. Earlier deliverables retain their original decisions and verification snapshots.

## Phase 2 Improvement Highlight

Phase 2 goes beyond the original widget-focused scope: users can request bounded financial calculations, track monthly/category budgets and spending forecasts, save custom Transactions views, choose Wallet fields, synchronize personal Wallet layouts, confirm folder removal, and design an app theme. These additions reuse the partner's authentication, financial data, native UI, and storage while adding validated contracts, explicit confirmation, reversible interactions, and feature-specific tests. The original widget workflow also gains clearer previews, safer editing, and conversational exploration of its figures.

### Demo Video

**D5 demonstration:** the team will upload the final link later. The D4 recording below is retained in the meantime.

https://github.com/user-attachments/assets/108cd13b-0c02-4933-913a-c606b961ffe6

D4 recorded Ask Savi walkthrough and project learnings (5 min 45 sec, with music), retained for context. It demonstrates the version recorded at that time. For the latest folder/sync behavior, use the current PR walkthroughs and this guide; the video does not demonstrate a combined D5 release. When the D5 recording is uploaded, update this section with the final link and the demonstrated version.
