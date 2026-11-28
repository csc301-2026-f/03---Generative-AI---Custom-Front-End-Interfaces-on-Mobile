# D4 Testing, Verification Evidence, and Handover

This guide pairs the submitted feature revisions with their test paths and observed GitHub results. It supplements the [user walkthroughs](../README.md#instructions) and [D4 submission](D4.md). Application links require access to the partner's private repository; the team must arrange reviewer access before grading.

## Test Version Matrix

The links below open Team 3's feature PRs, where reviewers can inspect the complete implementation and discussion. Member names identify the team's feature owners; a PR may include contributions from more than its author.

| Workflow | Team members | Feature PR | Client/backend and feature prerequisites |
| --- | --- | --- | --- |
| Create AI widgets from Ask Savi | Kaiwen Yang (Kevin), Yifei Yang | [#6593 — Widget creation](https://github.com/cheapreats/ce/pull/6593) | Compatible client/API and an authorized sample profile. |
| Compare and save widget designs; confirmation improvements | Yiting Gao (Tina) | [#6598 — Design selection](https://github.com/cheapreats/ce/pull/6598), [#8394 — Confirmation UI](https://github.com/cheapreats/ce/pull/8394), [#8460 — iOS scope actions](https://github.com/cheapreats/ce/pull/8460) | Sample account and period; category spending supports alternative previews. |
| Reopen, refresh, and organize the widget library | Yucheng Duan (Ethan) | [#6586 — Saved widgets and library](https://github.com/cheapreats/ce/pull/6586) | A saved widget owned by the active profile. |
| Remove Overview widgets with Undo | Ziheng Wang (Jerry) | [#6602 — Widget removal](https://github.com/cheapreats/ce/pull/6602) | A widget on Overview and its removal controls. |
| Generate and save an app theme | Junhua Zhou | [#7727 — App theme generation](https://github.com/cheapreats/ce/pull/7727) | `app_theme_generation` enabled and a compatible client. |
| Custom calculations | Kaiwen Yang (Kevin), Yifei Yang | [#8185 — Custom financial calculations](https://github.com/cheapreats/ce/pull/8185) | Matching feature client/API, configured model access, and confirmed financial scope. |
| Custom Transactions views, including their calculation dependency | Yucheng Duan (Ethan) | [#8481 — Custom Transactions views](https://github.com/cheapreats/ce/pull/8481) | Matching stacked feature client/API; the submitted version includes its calculation dependency. |
| Refinement, widget questions, month browsing, and Undo/Redo | Junhua Zhou | [#6736 — Widget refinement](https://github.com/cheapreats/ce/pull/6736) | Matching feature client/API and a saved native widget owned by the active profile. |
| Saved-plan reauthorization follow-up | Junhua Zhou | [#8535 — Saved-plan authorization](https://github.com/cheapreats/ce/pull/8535) | Verify the follow-up API revision against existing saved definitions. |
| Wallet account fields | Ziheng Wang (Jerry) | [#8326 — Wallet account fields](https://github.com/cheapreats/ce/pull/8326) | Matching feature client/API and an owned account with an applicable field. |
| Remove all account folders | Ziheng Wang (Jerry) | [#8468 — Account-folder removal](https://github.com/cheapreats/ce/pull/8468) | Matching feature client/API and local account folders to review before confirmation. |

### Version Notes

Use the same checkout for the API and mobile JavaScript bundle. A prebuilt development client also needs compatible native dependencies. The following SHAs pin the D4 test snapshots recorded in [D4 submission](D4.md); they are version references, not links to the complete feature implementation.

Each SHA identifies a full source tree, whose final commit may be a merge or a follow-up rather than the named feature's implementation. Review the feature PRs above for the team's changes; use these SHAs to reproduce the submitted version.

| D4 snapshot | Pinned application revision |
| --- | --- |
| Release baseline containing merged widget, library, removal, theme, and confirmation work | [`D4-team3`](https://github.com/cheapreats/ce/releases/tag/D4-team3), commit [`e663f4ebbc`](https://github.com/cheapreats/ce/commit/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0) |
| Custom calculations (#8185) | [`0c422e9ffd`](https://github.com/cheapreats/ce/commit/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b) |
| Custom Transactions views (#8481), including their calculation dependency | [`d80cc62124`](https://github.com/cheapreats/ce/commit/d80cc621249522032073366b3fda11e29dfd4a59) |
| Refinement and Undo/Redo (#6736) | [`c7c9f72cc5`](https://github.com/cheapreats/ce/commit/c7c9f72cc5b14eca2c1495a3084295802f2ada09) |
| Saved-plan authorization follow-up (#8535) | [`ab67469212`](https://github.com/cheapreats/ce/commit/ab67469212c52e030b0f16f84796e79e61870fea) |
| Wallet account fields (#8326) | [`06467ef27d`](https://github.com/cheapreats/ce/commit/06467ef27d2e3ad1ba702fa0143d10874e195d9f) |
| Account-folder removal (#8468) | [`54918afa1d`](https://github.com/cheapreats/ce/commit/54918afa1d6fde76c1a46c030aceff8b1671adbd) |

The open branches conflict, so these are separately pinned workflows rather than a verified combined release. Later PR-head changes or branch renames do not replace the D4 submission snapshots. The Transactions snapshot does not automatically include subsequent calculation commits. Passing checks on a newer head do not certify an older pinned revision. The video is a recorded demonstration, not a client/backend version manifest.

### Prepare an Isolated Checkout

For example, from an authorized clone of `cheapreats/ce`, create a calculations checkout:

```bash
git fetch origin 0c422e9ffd5ed25b4c554e6aac443e9fbe93430b
git worktree add ../ce-d4-calculations 0c422e9ffd5ed25b4c554e6aac443e9fbe93430b
cd ../ce-d4-calculations
```

Follow that commit's [local-development guide](https://github.com/cheapreats/ce/blob/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/docs/agents/local-development.md), environment templates, and dependency instructions. From `sba-mobile/`, run `npm ci` and the platform build script. Use `npx expo start --dev-client` only with an already compatible development client.

Before sign-in, point the client at this checkout's API and verify `make dev-status`. If another stack owns the default ports, use the guide's `DEV_PORT_OFFSET` procedure rather than stopping someone else's stack. Model credentials belong on the server. Use the documented test-account setup and sample financial data rather than a production customer's account.

### Reviewer Smoke Tests

| Test | Check against the selected workflow |
| --- | --- |
| Generate and save | Confirm the account/period, preview, save once, and reopen on Overview. Check that a repeated save does not create a second definition. |
| Empty or invalid scope | Distinguish no eligible transactions from failed retrieval. Reject unauthorized accounts and unsupported calculations without inventing a value. |
| Financial result | Compare result and source totals under the same confirmed dates, currency, transfer, refund, and split rules. |
| Saved workflow | Refresh without regeneration; cancel a scope edit and confirm the prior definition remains. |
| Reversible change | Preview before applying; verify the workflow's documented Undo/Redo semantics. Folder Undo only lasts while its chat card remains mounted. |
| Profile isolation | Switch profiles or sign out and ensure stale responses/local placement are not shown under another profile. |

These are reproduction steps, not a claim that this documentation task executed the application. No revision-matched installable D4 client, test-account provisioning record, or development API URL is included in the course documents. Obtain those from the listed owners before external testing.

## CI Results for the Submitted Revisions

The following is an evidence capture from GitHub check-run responses on **November 27, 2026 (Toronto)**. It distinguishes job success from full-suite success. No runs were dispatched or rerun to produce this table.

| Submitted revision | Recorded evidence | Meaning and outstanding checks |
| --- | --- | --- |
| Tagged release `e663f4ebbc` | [Mobile test job](https://github.com/cheapreats/ce/actions/runs/46097897943/job/140833529339): success. [Mobile validation](https://github.com/cheapreats/ce/actions/runs/46097897943/job/140833529361) and [Go job](https://github.com/cheapreats/ce/actions/runs/46097897943/job/140833529403) had no completed conclusion in the captured response. | Successful mobile testing is recorded. A completed, green backend/build result is not established by that response. |
| Calculations `0c422e9ffd` | [Mobile tests](https://github.com/cheapreats/ce/actions/runs/46025107701/job/140603730477): success. [Mobile validation](https://github.com/cheapreats/ce/actions/runs/46025107701/job/140603730645): failure; the job diagnostic names the TypeScript step. [Required Checks](https://github.com/cheapreats/ce/actions/runs/46025107701/job/140646064658): failure. | Backend and hermetic jobs in that run were skipped. Local test reports in the PR are additional author-reported evidence, not a passing full CI run. |
| Transactions `d80cc62124` | [Required Checks run](https://github.com/cheapreats/ce/actions/runs/45930111894): failure; mobile validation failed, mobile tests were cancelled, and backend/hermetic jobs were skipped. | Do not report this pinned revision as fully verified in CI. |
| Refinement `c7c9f72cc5` | [Mobile tests](https://github.com/cheapreats/ce/actions/runs/46098069036/job/140837919575): success; [mobile validation](https://github.com/cheapreats/ce/actions/runs/46098069036/job/140837919601) had no completed conclusion in the captured response. | The individual test result does not establish completion of all required jobs. |
| Wallet `06467ef27d` | [Required Checks run](https://github.com/cheapreats/ce/actions/runs/45971353982): failure, including static/policy/documentation gates; application CI and hermetic jobs were skipped. | Follow the failed-job diagnostics. A skipped application suite is not a pass. |
| Folders `54918afa1d` | [Required Checks run](https://github.com/cheapreats/ce/actions/runs/45676715272): failure, including static and policy gates; application CI and hermetic jobs were skipped. | A later run on a different revision does not validate the pinned D4 revision. |

Before grading, use each fixed commit's **Checks** view to read any subsequent completion or rerun. Preserve failing/cancelled/skipped results when reporting evidence. If a fix requires new code, agree on a new submission revision and update the version matrix and release notes together; do not silently replace a pinned SHA with a moving branch.

### Recheck Without Starting CI

With authorized GitHub CLI access, the following reads existing results only:

```bash
gh api repos/cheapreats/ce/commits/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/check-runs \
  --paginate --jq '.check_runs[] | [.name, .status, .conclusion, .details_url] | @tsv'
gh run view 46097898155 --repo cheapreats/ce
```

## Non-Functional Requirements Evidence

These sources map the README's NFR claims to tests at the relevant submitted revision. A test's existence shows what it asserts; execution status comes from the recorded CI jobs or explicitly identified local test reports.

| NFR | Reproducible source and verification boundary |
| --- | --- |
| Authorization, input validation, concurrency/rate limits | [Calculation security tests](https://github.com/cheapreats/ce/blob/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/sf1/api/rpc/handlers/manage_ai_widgets/calculation_security_test.go). The pinned calculation run skipped backend/hermetic execution; a complete remote pass remains unverified here. |
| Financial correctness | [Calculation evaluator tests](https://github.com/cheapreats/ce/blob/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/sf1/widgettree/calculation_test.go) and [RPC scenarios](https://github.com/cheapreats/ce/blob/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/smoke-tests/hermetic/definitions/customCalculation-rpc.hermetic.ts). Confirm execution at the same commit rather than inferring success from source code. |
| Client contract and plan-hash checks | [Calculation mobile service tests](https://github.com/cheapreats/ce/blob/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/sba-mobile/services/widgets/customCalculationService.spec.ts), with the successful calculation mobile job linked above. This does not replace backend authorization tests. |
| Saved-view compatibility and failure recovery | [Transactions preview tests](https://github.com/cheapreats/ce/blob/d80cc621249522032073366b3fda11e29dfd4a59/sba-mobile/components/custom-views/CustomViewPreviewCard.spec.tsx). The captured mobile job was cancelled, so its result is unresolved. |
| Refinement scope and stale-response handling | [Refinement service tests](https://github.com/cheapreats/ce/blob/c7c9f72cc5b14eca2c1495a3084295802f2ada09/sba-mobile/services/widgets/widgetRefinementService.spec.ts) and the successful refinement mobile job above. |
| Theme validation and persistence | [Theme tests](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/sba-mobile/theme/customTheme.spec.ts) and [hermetic theme scenarios](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/smoke-tests/hermetic/definitions/appTheme-rpc.hermetic.ts). The release mobile job passed; this table does not assert a completed hermetic pass for the release. |
| Performance and accessibility | Request deadlines, expression/query bounds, labels, and contrast rules are controls, not measured latency, load-test results, or full accessibility certification. No p95 latency or complete accessibility audit is supplied; do not invent one. |

## Deployment Evidence

At the tagged commit `e663f4ebbc`, [Railway Configuration run 46097898155](https://github.com/cheapreats/ce/actions/runs/46097898155) completed validation and both environment sync jobs successfully:

- [Development configuration sync](https://github.com/cheapreats/ce/actions/runs/46097898155/job/140833883138).
- [Production configuration sync](https://github.com/cheapreats/ce/actions/runs/46097898155/job/140833883228).

GitHub deployment records for both sync jobs report success, but their environment URLs are empty. The development log reports that configuration is already up to date. The [pinned Railway guide](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.railway/README.md) lists two services in development versus seventeen in production and explicitly states that applying configuration does not verify service startup/health. These are configuration-sync records, not proof of two healthy application environments.

To demonstrate the rubric's **automatic application deployment to dev and release/prod**, the partner/team still needs to provide, for each environment:

1. The automatically triggered application build/deploy record and exact source SHA.
2. The reachable API/environment address and matching mobile build or bundle revision, shared privately when required.
3. A health check followed by a representative authenticated widget smoke test and its expected result.

The [iOS workflow](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.github/workflows/expo_build_ios.yaml) is manually dispatched. No application deployment, mobile build, or infrastructure change is performed as part of this documentation update.

## Maintainer Handover and Recovery

### Configuration and Ownership

- Feature owners and submitted commits: [D4 submission](D4.md). Savi retains release approval and controls Railway/EAS credentials and distribution; a feature owner's name is not a promise of continuing operational support.
- Backend configuration: [API environment template](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/sf1/api/.env.example).
- Mobile configuration: [mobile environment template](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/sba-mobile/.env.example). `EXPO_PUBLIC_*` values are bundled into the app; never put provider keys there.
- Required service variable declarations and secret-preservation rules: [Railway guide](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.railway/README.md). GitHub environments hold environment-scoped tokens; no secret values belong in this repository.
- Test users/data: [partner test setup](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/sba-mobile/e2e/README.md). The owner supplies authorized sample-account access and applicable flags before a handover session.

Record the selected matrix row, actual client build ID, API address/revision, feature flags, and sample-data period together when supplying a test build. The documents identify source commits but do not yet supply this complete runtime pairing.

### Diagnose Before Restarting

1. Confirm the client and API implement the same feature revision; a tagged baseline client/API does not include all open PRs.
2. From the checkout that owns the local stack, run `make dev-status`. Inspect `dev/.logs/sf1-api.log` and `dev/.logs/hosted-mcp.log` as applicable; keep account data, tokens, and full financial payloads out of shared logs.
3. If the API needs restarting, follow the selected checkout's `make dev-restart-api` instructions. Do not kill unrelated stacks or replace another developer's data. Recheck health before signing in.
4. For shared/production services, use Savi's [operational playbooks](https://github.com/cheapreats/ce/tree/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/docs/infra_playbooks) and authorized operator access. A local reproduction does not authorize a production restart.

### Failed Deployments and Rollback

- Inspect the exact failed workflow step and environment. Development and production jobs can complete differently; a successful sync in one environment does not certify the other.
- The [Railway recovery procedure](https://github.com/cheapreats/ce/blob/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0/.railway/README.md#failures-retries-and-rollback) reruns a failed sync only while that commit is current `main`; superseded commits exit without applying. Read the current main run and live service state first.
- Configuration rollback uses a reviewed PR restoring the desired settings and the usual main-push automation. It does not restore database data or secret values, and there is no cross-environment automatic rollback.
- Application rollback is separate from configuration sync. The partner must select the known-good service/client revision and verify existing saved definitions remain readable; do not infer that reverting an app binary reverses persisted data changes.
- For calculation-specific mitigation, [the calculation guide](https://github.com/cheapreats/ce/blob/0c422e9ffd5ed25b4c554e6aac443e9fbe93430b/docs/ai-widgets/custom-financial-calculations.md) describes `WIDGET_CALCULATION_DISABLED_OPERATIONS`. Only authorized operators change shared environment settings.
