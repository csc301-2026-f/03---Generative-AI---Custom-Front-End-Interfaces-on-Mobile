# Developer Handoff — Savi AI Widgets

This guide explains how a new Savi contributor can run, change, test, and maintain Team 3's work. The final delivery is the combined application after Savi integrates the team's current final PRs, including the budget increment. Savi controls merge scheduling and automatically deploys merged CE changes using its existing configuration and operational process. Read the [user guide](../README.md) and [version notes](../deliverables/D5-handoff.md#version-notes). Application paths below are relative to **CE**, not this course repository.

The setup commands and paths were checked against the recorded source snapshots. The team-selected combined `demo/all-unmerged` snapshot also has [actual CI and hermetic results](../README.md#final-delivery-validation), recorded on December 7, 2026. A new manual device walkthrough or production deployment was not performed. At another revision, follow that checkout's `AGENTS.md`, manifests, and service documentation.

## Access and prerequisites

| Requirement | Setup and ownership |
| --- | --- |
| Private source | Savi repository administrators grant access to [cheapreats/ce](https://github.com/cheapreats/ce). If GitHub returns 404, check membership and authentication before treating the link as removed. |
| Node/npm | Current mobile CI uses Node 24. Root tooling, `sba-mobile`, and `smoke-tests/hermetic` have independent package/lockfiles; install in each directory you use. |
| Backend | Docker, Make, and Bazelisk; `sf1/.bazelversion` pins Bazel (9.0.0 in the inspected main). Bazel resolves the backend toolchain/dependencies. See [sf1 setup](https://github.com/cheapreats/ce/blob/main/sf1/README.md). |
| iOS | macOS, Xcode, a compatible simulator or registered device, and native build prerequisites from the mobile guide. |
| Android | Android Studio/SDK, a compatible emulator/device, and native build prerequisites from the mobile guide. |
| App runtime | Inspected main uses Expo SDK 57 / React Native 0.86.3. Use a matching development client: Expo Go lacks Savi's native modules. |
| Accounts and model access | Use CE's private E2E account/bootstrap documentation and synthetic financial data. A live natural-language request needs authorized server-side provider access; Ask Savi access also depends on the account's entitlement. Savi manages provisioning. |

Primary setup references: [CE local environment](https://github.com/cheapreats/ce/blob/main/dev/README.md), [mobile setup](https://github.com/cheapreats/ce/blob/main/sba-mobile/README.md), and [configuration/secrets](https://github.com/cheapreats/ce/blob/main/docs/config-values-and-secrets.md). Use the copy of each guide in the selected checkout for revision-specific behavior.

## First start

### 1. Clone and select one application snapshot

The recorded combined D5 check uses the pinned `demo/all-unmerged` snapshot in the [version notes](../deliverables/D5-handoff.md#version-notes). It excludes the current #9084 library extension and #9107 setup/preview improvements; use their pinned heads for isolated checks, and include both before the next full-scope integration run. For isolated pre-merge feature review, use the individual captured PR revisions there. For continued development after delivery, use the integrated version produced by Savi's scheduled merges; its official main SHA is recorded once integration completes. Use one checkout for API and mobile. The captured pre-merge main does not yet contain the whole agreed final feature set.

Read CE's root instructions and the relevant `sba-mobile/` and `sf1/` instructions. Preserve a dirty checkout before changing revisions. For a later contribution, follow CE's documented version-control tool order and create a descriptive feature/fix branch from the appropriate base.

### 2. Install root tooling and check dependencies

From the selected **CE root**, with Docker running:

```bash
npm ci
make check-deps
```

Resolve the check's reported missing tools before starting the stack. Root `npm ci` installs repository tooling; it does not install the mobile app or hermetic harness.

### 3. Start the local backend

In terminal A, from the CE root:

```bash
make dev-up
```

This command stays running and tails logs. In terminal B, from the same checkout:

```bash
make dev-status
curl --fail http://localhost:8080/healthz
```

Wait for startup and inspect any unhealthy component's log before signing in. The stack starts Docker dependencies and API/hosted-MCP services. `sf1/batch-job-worker/.env` is provisioned separately; without it, asynchronous imports/sync jobs remain queued and the worker is reported down. It is needed when testing those jobs, rather than implied by a healthy API alone.

If another checkout owns the default ports, set the same free offset in both terminals **before** these commands:

```bash
export DEV_PORT_OFFSET=1000
```

The API then uses port 9080, hosted MCP 48832, and other default ports shift too. Use `make dev-status` with that offset and `curl --fail http://localhost:9080/healthz`. Keep the same offset for mobile configuration, tests, and shutdown. Do not stop another checkout's services to free its ports.

| Default local service | Diagnostic entry point |
| --- | --- |
| API / JSON-RPC | `http://localhost:8080/healthz`; RPCs at `/rpc` |
| Hosted MCP | Port 47832; status/logs through the local stack |
| MongoDB / Redis | Ports 27017 / 6379; local test data only |
| Mailpit | `http://localhost:8025`; local sign-in mail capture |
| MinIO | Local object storage on port 9000 |

The stack copies missing service configurations from `dev/env/sf1-api.env` and `dev/env/hosted-mcp.env`. Existing `.env` files are preserved; changed templates do not refresh them automatically. Review differences before replacing configuration. Root `.env` is not a shared service configuration source.

### 4. Install mobile dependencies and configure local sign-in

In terminal B:

```bash
cd sba-mobile
npm ci
cd ..
make dev-mobile
```

`make dev-mobile` writes the local HTTPS API origin into ignored mobile `.env.local`; OAuth and RPC must use the same origin. **Without a local override, mobile defaults to production.** Check the resolved endpoint before signing in or running a mutating walkthrough.

Trust this checkout's generated local OAuth CA on the chosen simulator/device using [device selection and CA setup](https://github.com/cheapreats/ce/blob/main/dev/array-sandbox.md#explicit-device-selection) and the [platform login instructions](https://github.com/cheapreats/ce/blob/main/sba-mobile/e2e/README.md). A phone/emulator must reach the configured host; its `localhost` is not necessarily your Mac. Keep the checkout/offset/device combination consistent. Do not work around failed sign-in by disabling TLS validation.

`EXPO_PUBLIC_API_TARGET`, `EXPO_PUBLIC_RPC_URL`, and related endpoint settings are bundled at build/Metro time. After a change, restart Metro with `--clear`. Use `make dev-mobile-clear` from the CE root to remove the generated local overrides when intentionally returning to another environment.

### 5. Build or connect a compatible native client

From `sba-mobile/`, choose your platform:

```bash
npm run ios
```

or:

```bash
npm run android
```

With a compatible client already installed, run:

```bash
npx expo start --dev-client --clear
```

Open that development client and connect it to this Metro session. An [internal client download](https://github.com/cheapreats/ce/blob/main/sba-mobile/development-client.md) may save a native build, but verify runtime/native dependencies first. Native-module changes require rebuilding/reinstalling the client; clearing Metro cannot add missing native modules. Follow the mobile guide for clean prebuild recovery and preserve local generated-directory changes before any destructive regeneration.

### 6. Sign in, prepare data, and verify a first feature

Use the [private E2E setup](https://github.com/cheapreats/ce/blob/main/sba-mobile/e2e/README.md) for the selected platform and authorized local test account. Keep its credentials and bootstrap material in CE/private configuration. Set up synthetic data using the checkout's seeding instructions (`make dev-seed` is the local stack's seed entry point); do not assume generic seed data covers every widget case.

Prepare one owned account with known income/expenses, a savings account with canonical transfers, and an empty period. Use a single supported currency for calculations. Folder tests need the personal Wallet and enough visible accounts to form a valid folder. Field tests need a genuinely stored, applicable account attribute. Record exact dates/timezone and expected totals so a later month does not turn a relative-date demo into an empty result.

Enable only the selected workflow's approved local flags and configure server-side model access. On the merged baseline, generate a category-spending view, confirm scope, save once, reopen from **Customize Widgets**, and toggle Overview visibility. Then follow the [feature walkthrough](../README.md#user-walkthrough) for the selected snapshot. Check API response and rendered result; a running Metro process alone is not a successful smoke test.

## Code map and extension points

Paths marked with an open PR are present in that feature snapshot; do not expect them all on main.

| Concern | CE entry points | When extending it |
| --- | --- | --- |
| Native widget contract/rendering | `sf1/widgettree/`; `sba-mobile/components/ai-widgets/WidgetRendererRegistry.tsx` | Add allowlisted components/bindings with matching server validation and mobile rendering. Reject executable/generated code. |
| Generation and saved definitions | `sf1/api/rpc/handlers/generate_supported_widget_view/`; `sf1/api/rpc/handlers/manage_ai_widgets/` | Keep authentication, scope confirmation, duplicate-save protection, and revision checks on the server. |
| Widget setup and preview (#9107) | `sba-mobile/components/ask-savi/scope-editor/`, `WidgetScopeEditor.tsx`; `sba-mobile/components/generated-widgets/WidgetPreviewSheet.tsx`, `WidgetPreviewValues.tsx`, `widgetFeedback.ts`; `sba-mobile/docs/widget-design.md` | Keep pending picker edits separate until Done, preserve selection on search/return, validate the existing snapshot before read-only inspection, retain signed/separate-currency values, and preserve the existing idempotent save/placement actions. |
| Saved-widget library/detail | `sba-mobile/screens/widgets/SavedAiWidgetScreen.tsx`; `docs/ai-widgets/US-03/` | Keep cloud definitions separate from refreshed snapshots and device-local Overview placement. Clear stale values on profile changes. |
| Widget library discovery (#9084) | `sba-mobile/screens/widgets/MyWidgetsScreen.tsx`, `widgetLibraryView.ts`, `useWidgetLibraryPreferences.ts`; `sba-mobile/services/widgets/widgetLibraryPreferenceService.ts` | Keep selectors local to presentation; preserve counts, stable ties, profile/user isolation, hydration/write ordering, and explicit storage retry. Sorting must not reorder Overview or refetch financial data. |
| Calculations (#8185) | `sf1/widgettree/calculation*`; calculation handlers under `manage_ai_widgets/`; `sba-mobile/services/widgets/customCalculationService.ts` | Update typed plan validation, evaluator, hash/response checks, renderer bindings, and security/financial tests together. The mobile service does not execute financial formulas. |
| Budgets and forecasts (#8883) | `sf1/api/aiwidgets/budget.go`, `category_budget.go`, `spending_forecast.go`; `sba-mobile/components/ai-widgets/SavedBudgetWidgetEditor.tsx`; `sba-mobile/services/widgets/` | Preserve confirmed intent/scope, shared financial snapshots, same-ID editing, missing-limit/conversion handling, forecast evidence, and source-data retention on widget deletion. Integrate after #8185. |
| Transactions views (#8481) | `sba-mobile/components/custom-views/`; saved-filter/list-transactions handlers and hermetic definitions | Preserve older saved-filter payloads and view definitions during unrelated updates. Test apply/save/Undo and scope/query bounds. |
| Wallet fields (#8326) | `sf1/widgettree/fields.go`; `sba-mobile/services/widgets/accountFieldWidgetService.ts`; account-field chat/Wallet components | Update the catalog, authorized value loader, native field presentation, and tests together. Check actual catalog entries rather than the PR's older title. |
| Personal Wallet sync (#8468) | `sba-mobile/components/agents/AccountLayoutSyncAgent.tsx`; `sba-mobile/services/accountLayoutService.ts`; `get_account_layout/` and `save_account_layout/` handlers | Preserve Identity/personal-profile isolation, revision-checked field patches, offline behavior, and current-state conflict handling. Collapsed state stays local. |
| Folder chat tools (#8896/#9046) | `sf1/api/rpc/handlers/send_ai_chat_message/tools/`; accounts agent; `AccountFoldersChatCard` | Read only visible accounts; require compatible cards and explicit user confirmation. Preserve shared-chat restrictions and stale-Undo protection. |
| Refinement (#6736) | `sba-mobile/services/widgets/widgetRefinementService.ts`; refinement Redux slice; `refineAiWidget` tests | Preserve financial scope, compare proposals before Apply, and validate revisions through Undo/Redo. |
| Themes | `sba-mobile/theme/`; `sba-mobile/theme/README.md`; theme chat components | Validate supported tokens and required contrast pairs; keep trial and persisted account theme distinct. |

Architecture references: [saved-widget contracts](https://github.com/cheapreats/ce/tree/main/docs/ai-widgets/US-03), calculation design in the selected checkout's `docs/ai-widgets/custom-financial-calculations.md`, [mobile architecture](https://github.com/cheapreats/ce/blob/main/sba-mobile/architecture.md), and [theme guide](https://github.com/cheapreats/ce/blob/main/sba-mobile/theme/README.md).

For a new feature, agree on the RPC/schema and persistence ownership first. Implement server validation and authorization, then typed mobile contracts, native presentation, explicit confirmation, and recovery behavior. Advertise required client capabilities and retain a safe older-client path. Test profile changes, malformed inputs, retries, and revision conflicts alongside the successful workflow. Keep the PR focused and follow the checkout's review/CI rules.

## Testing and verification

Run focused checks from the owning project. A missing test file usually means the wrong feature snapshot; verify the version before installing or changing code to compensate.

### Mobile

From `sba-mobile/`, after `npm ci`:

| Snapshot / affected feature | Focused command |
| --- | --- |
| Merged theme workflow | `npm test -- --runInBand theme/customTheme.spec.ts` |
| Widget setup / preview (#9107) | `npm test -- --runInBand components/ask-savi/WidgetScopeEditor.spec.tsx components/ask-savi/WidgetSheetFocus.spec.tsx components/generated-widgets/WidgetPreviewSheet.spec.tsx components/generated-widgets/WidgetPreviewValues.spec.tsx components/generated-widgets/widgetFeedback.spec.ts` |
| Library discovery (#9084) | `npm test -- --runInBand screens/widgets/widgetLibraryView.spec.ts screens/widgets/useWidgetLibraryPreferences.spec.ts services/widgets/widgetLibraryPreferences.spec.ts services/widgets/widgetLibraryPreferenceService.spec.ts` |
| Calculations or Transactions | `npm test -- --runInBand services/widgets/customCalculationService.spec.ts` |
| Budgets / forecasts | `npm test -- --runInBand services/widgets/budgetWidget.spec.ts services/widgets/categoryBudget.spec.ts services/widgets/budgetInvariants.spec.ts` |
| Transactions | `npm test -- --runInBand components/custom-views/CustomViewPreviewCard.spec.tsx` |
| Wallet fields | `npm test -- --runInBand AccountFieldWidgetChatCard.spec.tsx WalletFieldPreview.spec.tsx` |
| Wallet layout sync | `npm test -- --runInBand AccountLayoutSyncAgent.spec.tsx accountLayoutSync.spec.ts` |
| Refinement | `npm test -- --runInBand services/widgets/widgetRefinementService.spec.ts` |

Use the owning project's lint configuration on changed files. For mobile contract/type changes, the documented type check is:

```bash
NODE_OPTIONS=--max-old-space-size=20480 node check-types.cjs
```

It can require substantial memory. Follow the selected revision's mobile guide and CI baseline policy; do not hide new diagnostics by broadening the baseline.

### Backend and authenticated integration

From `sf1/`, for widget/calculation changes:

```bash
bazel test //widgettree/... //api/rpc/handlers/manage_ai_widgets/... --test_output=errors
```

For other handlers, choose their affected Bazel targets and dependents under the selected checkout's verification policy. Use Bazel for backend builds/tests.

Hermetic RPC tests need a local stack started in CI fixture mode. Stop only your own ordinary stack first. From the CE root, in a dedicated terminal:

```bash
./dev/dev.sh up --no-lb --ci
```

In another terminal at the same root, with the same `DEV_PORT_OFFSET` if one was selected:

```bash
make dev-status
eval "$(./dev/dev.sh env)"
cd smoke-tests/hermetic
npm ci
npm run test:hermetic:filter -- customCalculation
```

Choose definitions available in the selected snapshot: `monthly-widget-design`, `monthly-budget-widget`, `category-budget-widget`, `next-month-spending-forecast`, `confirmAskSaviBudgetEdit`, `customCalculation`, `listTransactions-custom-view`, `generateAccountFieldWidget`, `updateAccount-walletFields`, `accountLayout`, `refineAiWidget`, or `appTheme`. Read their files under `smoke-tests/hermetic/definitions/` for exact names and expectations. Direct npm invocations require the exported stack environment; this is especially important with shifted ports. From the CE root, `make domain-test METHOD=<methodName>` is the supported domain runner.

The tests cover structured requests. Also perform a natural-language walkthrough with authorized model access to verify routing, clarification, and the native card. Use an authorized test account, check stored state after save/reopen, and exercise at least cancellation, one failure/retry, and an empty-data case. Wallet sync additionally needs a second session/client and an offline/concurrent-save check. Record platform, mode, app/API revision, dataset, and result. Do not infer Android coverage from an iOS capture or vice versa.

### Existing CI results

CE selects required lanes by changed paths. Run only the focused local checks appropriate to a change, then inspect remote results at that PR head. Read-only examples:

```bash
gh pr checks 8185 --repo cheapreats/ce
gh run list --repo cheapreats/ce --branch feat/phase2-widget-cash-flow --limit 5
```

Use the selected PR/branch rather than blindly reusing this example. A successful individual job, an author-reported local test, and a complete required-check pass are different evidence. Read failed logs before rerunning; do not dispatch full suites or deployments simply to collect screenshots. Current functional reports and captured PR-head CI results are summarized in [Final Delivery Validation](../README.md#final-delivery-validation), including the selected integrated demo snapshot; Savi's eventual main deployment retains its own revision. Existing D4 results retain their original date and revisions in the [D4 verification record](../deliverables/D4-verification.md).

## Configuration and release management

| Configuration | Location and treatment |
| --- | --- |
| Local service environment | `dev/env/` templates and service-local `.env` files. Root does not load one global `.env`. Existing generated files are not silently refreshed. |
| Mobile endpoints | `sba-mobile/.env.example`, private local overrides, and `make dev-mobile`. `EXPO_PUBLIC_*` is public bundle configuration, never a secret store. |
| Model/provider credentials | Backend/private service configuration following CE's configuration guide. Provision authorized values through Savi's administrators; never put them in mobile/public files. |
| Deployment variables | `.railway/variables.json`, scoped to project/environment/service. New required secrets use `null` declarations and are privately provisioned; literals are non-secret values. Follow secret-preflight and configuration review. |
| Mobile distribution | `sba-mobile/eas.json` and `.github/workflows/expo_build_ios.yaml`. Development profiles need a compatible runtime and Metro; preview/production distribution has different packaging and signing requirements. |

| Control in its feature snapshot | Operational meaning |
| --- | --- |
| `app_theme_generation` | Enables AI theme generation for eligible clients/accounts. |
| `wallet_layout_sync` | Enables personal Wallet synchronization. The PR currently describes it as off in production/on locally. Disabling it stops sync while retaining the last device layout and stored server copy. |
| `ask_savi_folder_changes` | Enables folder-change cards in addition to layout sync and compatible client capability. The PR describes production as disabled. Turning it off prevents new proposals; do not treat a flag change as undoing prior removals or revoking already-issued cards. |
| `WIDGET_CALCULATION_DISABLED_OPERATIONS` | Backend operation denylist. Disables specified calculation operations for proposals/execution; stored definitions/history remain readable. |

Change flags through the configuration/feature-flag mechanism documented in that checkout. Confirm the target profile/environment and effective value; do not invent an admin UI or silently enable an experimental feature for production users. Client capabilities and account entitlements are additional gates, not interchangeable with flags.

Savi's existing staff manage merge/release scheduling, configuration, automatic CE deployment after merge, and mobile distribution. The delivery scope is already the current final PR set in the [recorded dependency order](../deliverables/D5-handoff.md#integration-and-release-work). The designated integrated demo commit already has [Final Delivery Validation](../README.md#final-delivery-validation). Use its recorded type/lint and backend/RPC diagnostics when continuing development; record a new result when fixes change the snapshot. Retain the eventual main merge/deployment revision and runtime smoke-test result within Savi's normal release process. The local setup above equips future contributors; it does not require Savi to establish a new production configuration or deployment workflow.

Within that established process, runtime deployment, configuration synchronization, and native app distribution have their own records. Check the deployed revision and compatible client when verifying a workflow; use Savi's existing configuration rather than creating a parallel deployment setup.

## Diagnosis and recovery

| Symptom | Check and recovery |
| --- | --- |
| API does not start | Run `make dev-status`, then read `dev/.logs/` for the failing service. Check Docker, ports, service configuration, and dependency-check output. Use the same checkout/offset. |
| Local sign-in fails | Verify OAuth and RPC use the same HTTPS origin, the selected device trusts this checkout's CA, and Metro was restarted after endpoint changes. Follow the platform login guide; restarting the API mid-login can invalidate the flow. |
| App reaches production unexpectedly | Inspect bundled endpoint overrides; run `make dev-mobile` for the intended local stack, restart Metro with `--clear`, and sign in again against that origin. |
| Native Worklets/module mismatch | Rebuild/reinstall a development client matching the lockfile and native modules. Follow mobile troubleshooting; Metro cache clearing alone is insufficient. |
| Model request fails but API health passes | Check authorized server-side provider configuration, model/network errors, entitlement, flags, and supported components. Use structured hermetic tests to separate data/contract failures from model routing. |
| Saved widget has stale data or a revision conflict | Reload the current definition and refresh under current permissions; do not show cached figures as a successful refresh. Preserve the user's saved definition during retry. |
| Wallet sync loses an unsaved local edit | Check the server revision/conflict message and make the intended edit again after applying the current layout. Retain evidence of timing; do not overwrite the server layout using stale revisions. |
| Folder chat gives a generic sentence | Check current reply filtering, routing, both flags, personal profile, and card capability. The tracked #8896/#9046 issue can hide summaries/refusal reasons. No card means no confirmed action. |

For a local API-only restart, `make dev-restart-api` builds/starts that checkout's API and preserves data. To restart your full stack after configuration changes, stop it with `make dev-down`, then start it again. Confirm health and sign in after the restart.

For a deployed incident, Savi's release owner first identifies the affected environment, deployment revision, client runtime, and effective flags. Contain the specific workflow using its supported controls, then use the partner's reviewed deployment-history/revert procedure to restore a known compatible revision. Check persisted-format compatibility and client support before switching versions; a rollback is not a database reset. Restore health, authenticated access, saved-data loading, and the affected smoke test before considering the incident recovered. See [production topology](https://github.com/cheapreats/ce/blob/main/docs/production-topology.md) and [operational playbooks](https://github.com/cheapreats/ce/tree/main/docs/infra_playbooks).

Savi's administrators retain GitHub, Railway, EAS/store, and provider-account access. Runtime credentials should remain with that organization so student accounts are not required for later releases. Log errors/request identifiers and minimum necessary diagnostics, not tokens or full financial payloads.

## Stop local development

From the checkout that started the stack, with the same offset:

```bash
make dev-down
```

This stops services and preserves data. Stop your Metro process and any simulator you started. Follow CE's teardown instructions for disposable test stacks: offset-stack teardown can remove that stack's containers/volumes. `make dev-reset` removes local data and reseeds; use it only when intentionally discarding that test dataset. Neither is a repair step for partner/production data.
