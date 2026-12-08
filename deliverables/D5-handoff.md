# D5 Handoff Record — Team 3

This record accompanies the updated [user README](../README.md) and [developer handoff](../docs/developer-handoff.md). **Final delivery is defined as the already-merged team work plus the current final team PRs below after Savi merges them together.** The team has confirmed this scope; Savi's internal scheduling accounts for the pending merges. Savi automatically deploys merged CE changes and its staff already manage production configuration, access, and application distribution. D5 retains the existing README requirements.

**Status captured:** December 7, 2026 (Toronto), using the team-confirmed handoff scope, CE source, PR verification reports, and current-head GitHub checks. Actual recorded validation is included in the [README](../README.md#final-delivery-validation). For combined verification, the team selected `demo/all-unmerged`; its fixed snapshot was tested through the existing self-hosted CI and hermetic workflows linked in the README. No production deployment or partner email was sent.

## Implementation status

| Area | Observed source status | Handoff meaning |
| --- | --- | --- |
| Original generation, selection/save, library/refresh, and removal | #6593, #6598, #6586, #6602 merged | Available in source; verify the actual installed client/API pairing before claiming release availability. |
| Theme generation and confirmation improvements | #7727, #8394, #8460 merged | Follow capability, entitlement, and feature-flag requirements. |
| Widget library discovery — Yifei Yang | #9084 open; mobile-only, based on refreshed main and merged #6586 | Included in final delivery. No dependency on #8185 or new backend contract. The captured current head is absent from the previously tested demo snapshot. |
| Widget setup and preview — Yiting Gao | #9107 open; extends the merged preview/save flow | Included in final delivery: account/month/timezone pickers, read-only expanded previews, and safe save/placement feedback. Its current head is outside the tested demo snapshot. |
| Calculations, budgets/forecasts, and Transactions views | #8185, #8883, #8481 open; budgets and Transactions depend on calculations | All are included in final delivery. Review feature snapshots before integration; preserve dependency order when Savi merges them. |
| Native refinement and saved-plan authorization | #6736 and #8535 open | Included in final delivery; awaiting Savi integration. |
| Wallet fields | #8326 open | The captured source catalog contains multiple fields, despite the older interest-rate-only PR title/description. |
| Wallet sync, folder reads, and folder changes | #8468, #8896, #9046 open | Included in final delivery in dependency order; Savi controls rollout and compatible clients. |
| Supporting hosted-MCP/trip test follow-up | #7732 open | Latest team test/documentation follow-up; adds no separate user-facing feature. |

Open status records integration timing. The agreed final scope includes these PRs; their captured functional results, failed/skipped checks, and the post-merge validation status are recorded in [Final Delivery Validation](../README.md#final-delivery-validation).

## Version notes

PR links identify Team 3's final changes. The full SHAs below pin the current PR submissions for reproducible pre-merge review. Final delivery combines them with the merged team baseline through Savi's normal integration process. The integrated demo SHA below is the combined validation target; the eventual official main merge/deployment will have its own revision. A source tree's final commit message may concern other upstream work; the PR remains the contribution reference.

| Source snapshot | Reference | Full application revision |
| --- | --- | --- |
| Team-designated combined validation snapshot | [demo/all-unmerged](https://github.com/cheapreats/ce/tree/fa01ce50c514a653d23fdf7c7984b123ed7e4487) | `fa01ce50c514a653d23fdf7c7984b123ed7e4487` |
| Inspected current main baseline | [CE main](https://github.com/cheapreats/ce/tree/4b085d628d0654cb35eeff5a50c665e49518ec72) | `4b085d628d0654cb35eeff5a50c665e49518ec72` |
| Widget library filters, sorting, and scoped view preferences — Yifei | [#9084](https://github.com/cheapreats/ce/pull/9084) | `288b02fd332aa3f5b4dd2e9935bbd659231145fa` |
| Widget setup, preview inspection, and save feedback — Yiting | [#9107](https://github.com/cheapreats/ce/pull/9107) | `c696e736990f21e0481494a87b1b3a1138e2ccb8` |
| Custom calculations | [#8185](https://github.com/cheapreats/ce/pull/8185) | `9f6390c1c87736b5c65497a1bf9268cdf0dcb5a0` |
| Budgets and spending forecasts | [#8883](https://github.com/cheapreats/ce/pull/8883) | `c964d7268d2363108df355bb54ae5f1aed08cbd8` |
| Custom Transactions views | [#8481](https://github.com/cheapreats/ce/pull/8481) | `dfaa16c66d2db03f3acb0171f2079fed679b82e0` |
| Saved-widget refinement and questions | [#6736](https://github.com/cheapreats/ce/pull/6736) | `d78cfcd4dda8fa9ce4fccddb6f581fe9b2e284ca` |
| Saved-plan authorization follow-up | [#8535](https://github.com/cheapreats/ce/pull/8535) | `ab67469212c52e030b0f16f84796e79e61870fea` |
| Wallet account fields | [#8326](https://github.com/cheapreats/ce/pull/8326) | `fa94090f60cb7487e2e4e606097e55837d60ae40` |
| Personal Wallet layout sync | [#8468](https://github.com/cheapreats/ce/pull/8468) | `46edf8fd5082ffc38383b91a4f224b37bfdd92e2` |
| Read synced Wallet folders | [#8896](https://github.com/cheapreats/ce/pull/8896) | `ed3947b04d5e51dfdd1dd5bb69bfde21e025aeab` |
| Confirmed folder changes | [#9046](https://github.com/cheapreats/ce/pull/9046) | `436969bee478b22486dc90013f515b2abed51974` |
| Supporting hosted-MCP/trip tests | [#7732](https://github.com/cheapreats/ce/pull/7732) | `3d79bfea38c11fea57759f929a54f56c15f4ec64` |

The folder dependency comparisons at capture show #8896 includes the captured #8468 head and #9046 includes the captured #8896 head. GitHub currently reports #9046's base as `main`, although its description lists the dependency chain. Preserve the required behavior and recheck ancestry after rebasing; the base label alone does not demonstrate integration readiness.

For the team-designated combined validation snapshot:

```bash
git clone https://github.com/cheapreats/ce.git ce-handoff
cd ce-handoff
git fetch origin demo/all-unmerged
git switch --detach fa01ce50c514a653d23fdf7c7984b123ed7e4487
```

To inspect calculations instead, from that clean CE clone:

```bash
git fetch origin pull/8185/head
git switch --detach 9f6390c1c87736b5c65497a1bf9268cdf0dcb5a0
```

For another open feature, fetch `pull/<PR number>/head` and detach at its full revision in the table. Verify with `git rev-parse HEAD`. Use that checkout's API, mobile bundle, dependency lockfiles, and setup documentation together. Create a descriptive branch when making changes; do not combine all feature snapshots through an unreviewed merge.

The [D4 release](https://github.com/cheapreats/ce/releases/tag/D4-team3), [D4 submission](D4.md), and [D4 verification](D4-verification.md) retain their original revisions and results. This table does not replace the D4 tag or retroactively certify it.

## Integrated snapshot diagnostics

**Target:** the combined validation snapshot pinned above, based on the branch author's main reference `4ee863a6df`. Git ancestry checks confirm the 10 PR heads originally captured for the run are included. The later-added current #9084 and #9107 revisions are not ancestors, so these runs do not cover the library extension or setup/preview improvements. The branch also contains hand-resolved saved-widget/budget/refinement integration, recomputed RPC count constants, a transfer-rule adjustment in calculation details, and removal of a development-only pending Transactions preview row. The checked snapshot is a demo/rehearsal state, not an official production merge or deployment.

**Runs:** [CI Main](https://github.com/cheapreats/ce/actions/runs/47942168699) and [Hermetic Tests](https://github.com/cheapreats/ce/actions/runs/47942174272), both dispatched against the exact same snapshot on December 7, 2026. Actual outcomes are in the [README result table](../README.md#integrated-snapshot-results).

### Widget library extension coverage

Yifei Yang's [#9084](https://github.com/cheapreats/ce/pull/9084) adds placement/type/date/search combinations, contextual counts, stable sorting, removable criteria, and local view preferences scoped to the signed-in user and personal profile. It extends the merged widget library, is based on refreshed main, and is independent of #8185; no backend endpoint or database migration is added.

Its captured head is pinned in the version table. GitHub comparison confirms that head is not contained in the tested demo revision, and `widgetLibraryView.ts`, `WidgetLibraryResults.tsx`, and `widgetLibraryPreferenceService.ts` are absent from that snapshot. The earlier 10/10 ancestry result remains valid for the original set; it is not an 11/11 final-scope pass. Include #9084 in the next integrated snapshot before recording a combined result for the expanded delivery.

The [PR's verification record](https://github.com/cheapreats/ce/pull/9084#verification) reports 227 passing mobile tests across 10 suites, focused lint with no errors and nine existing warnings, and a full typecheck with one `formatHundredths` diagnostic independently reproduced on its base. At capture, a metadata rerun was in progress and an earlier same-head Required Checks run had failed. These are independent PR reports/checks; no new application or device test was run for this documentation addition.

### Widget setup and preview coverage

Yiting Gao's [#9107](https://github.com/cheapreats/ce/pull/9107) improves account/month/timezone selection, compact nested sheets, keyboard-aware actions, read-only expanded chart/Values, and messages for uncertain saves versus failed dashboard placement. Scope edits remain local until Done; Cancel discards them. Preview inspection reuses the validated snapshot without saving or regenerating. The PR also repairs a missing formatter import and follow-up inventory/auth-catalog documentation, without adding an API contract, migration, or production configuration.

The captured head is pinned in the version table; its source tree matches the PR's current verification tree. GitHub comparison shows that head is not included in the tested demo snapshot. Neither this addition nor #9084 changes the original 10/10 ancestry result into a full-scope pass. Both must be included before the next combined check.

The [current PR report](https://github.com/cheapreats/ce/pull/9107#verification) records 35 suites / 507 passing focused mobile tests, no TypeScript diagnostics, and 26/26 presubmit groups passed, including 1,057 passing cached backend targets. Full lint before the final picker delta had 0 errors / 4,263 warnings; final four-file lint had 0 errors / 3 existing warnings. These are author-reported checks, not a new run by this documentation update. Captured remote PR policy and Required Checks failed; application/hermetic jobs were skipped, as linked in the README.

Native evidence covers Android API 37, Light Mode, synthetic local data and a deterministic chat fixture. The PR reports matching chart/Values totals, preserved selection, Cancel/Done and reachable actions at double font scale. Current picker checks did not repeat Save/dashboard/reopen; that flow and the full mobile/hermetic passes belong to the earlier revision labeled in the PR. Native iOS, Dark Mode, TalkBack, physical devices and live natural-language handling are not verified by this evidence.

### Mobile diagnostics

The TypeScript job reports 15 new diagnostics. Emitted groups include unknown state/spread types in `AccountLayoutSyncAgent.spec.tsx`; possibly undefined folder values; `UnknownAction` imported from Redux Toolkit; navigation and `popTo` mock types; account-field catalog typing; and the missing `ACCOUNT_FIELDS` entry in `widgetPresentation.ts`. See the [typecheck job](https://github.com/cheapreats/ce/actions/runs/47942168699/job/147058915006) for the complete report.

The lint job reports four errors:

| CE mobile path | Diagnostic | Relation to demo base |
| --- | --- | --- |
| `components/accounts/ExistingProductPicker.tsx:108` | `useEffect` omits dependency `kind`. | This file and the ESLint configuration are unchanged from the stated demo base. A baseline CI run was not repeated. |
| `components/ask-savi/ChatComponentRenderer.tsx:13` | `BudgetEditChatCard` import ordering. | Changed in the integrated source. |
| `components/shared/transactions/transactions-flat-list/useSectionData.ts:179` | `useMemo` retains unnecessary dependency `hasActiveFilters`. | Changed in the integrated source, including the demo-only preview-row removal. |
| `services/BudgetEditService.ts:1` | Filename must use camel case (`budgetEditService.ts`). | Added by the budget increment. |

Jest and the receipt-date regression did not execute because lint failed first. Do not use the successful feature-level reports as substitutes for those skipped integrated checks.

### Backend and RPC outcome

The full `sf1` Bazel build passed. Its configured test command executed **1,060 Bazel test targets: 1,056 passed and 4 failed**. The later Lobby browser/integration/release checks were skipped. The [backend job](https://github.com/cheapreats/ce/actions/runs/47942168699/job/147058914779) records these failures:

| Failed target | Recorded failure |
| --- | --- |
| `//sf1-proxy/internal/signer:signer_test` | `TestVerifyRejectsTamperedToken` expected an error for its tampered-token fixture. This is an assertion result, not a demonstrated production exploit. |
| `//api/access:access_test` | `TestCatalogHasNoRemainingInlineMethods`: remaining-policy method count was 131; assertion expected 130. |
| `//probers:catalog_test` | Probe definitions missing for `manageTargetAllocation` and `generateAccountFieldWidget`. |
| `//probers/cmd/rpc-inventory:rpc-inventory_test` | `confirmAskSaviBudgetEdit` missing its case plan and documentation ownership. |

The separate standalone MongoDB ledger preflight executed **13 Bazel test targets: 12 passed and `//api/aiwidgets:aiwidgets_test` failed**. Its two failing assertions were:

- `TestExpenseDetailsMatchAnalyticsContributions`: the result contained an `excluded-journal` fixture that the assertion expected to omit.
- `TestCashFlowDetailsCombineJournalEffectsIntoNetContribution`: the fixture returned 7000 where the expected net contribution was 3000.

OAuth and split-lifecycle preflights passed. The full HTTP RPC/hermetic suite was skipped after the ledger failure. The workflow labels failures before its environment-ready marker as `environment-failure`; its log nevertheless records concrete Go assertion failures, rather than demonstrating a runner fault. These results are separate from the ordinary backend test environment above.

### Execution boundary

The runs use the repository's existing self-hosted workflows and isolated test infrastructure. Manual device flows were not rerun in this session. The local access-catalog check passed with 558 RPC declarations, and the targeted integration diff passed `git diff --check`.

Application build, type/lint, and integration outcomes come from the linked CI runs. Local checks in this session cover source ancestry, the generated access catalog, and whitespace consistency; they do not stand in for application test execution.

## Partner feedback and product changes

| Documented feedback or need | Implementation response | What the handoff preserves |
| --- | --- | --- |
| Clearer user flow and visible feedback after actions | Confirmation/design selection work in [#8394](https://github.com/cheapreats/ce/pull/8394), [#8460](https://github.com/cheapreats/ce/pull/8460), extended by Yiting's setup/preview work [#9107](https://github.com/cheapreats/ce/pull/9107); see the [earlier review](D2/iteration-02-review.md) and [product evolution](D3/product-evolution.md) | Scope and preview before saving; distinct save states, cancellation, retry, and recovery instructions. This is not a new claim of final partner acceptance. |
| Reuse the existing Savi application instead of isolated generated screens | Shared native widget contracts and library in [#6586](https://github.com/cheapreats/ce/pull/6586), reused by later feature PRs | Code map, persistence boundaries, native-component allowlists, and compatible older-client behavior. |
| Ralph's Wallet design review: sync first, then let Ask Savi read and propose changes | [#8468](https://github.com/cheapreats/ce/pull/8468) → [#8896](https://github.com/cheapreats/ce/pull/8896) → [#9046](https://github.com/cheapreats/ce/pull/9046) | Corrected feature mapping, separate flags, explicit confirmation, offline/conflict behavior, and unresolved rollout decisions. |
| A future contributor must work without student-held setup knowledge | Ordered [developer setup](../docs/developer-handoff.md#first-start), code map, scoped tests, and operations | Savi-owned access/configuration channels and concrete checkpoints, rather than requiring a student to provide each build or explain the environment. |

## Integration and release work

1. **Deliver the agreed PR set.** The latest team PRs in the version table, together with already-merged team work, define final delivery. Savi schedules the merges and automatically deploys the merged CE code using its existing environments. Keep source status accurate until integration finishes.
2. **Respect dependencies.** Include the library extension #9084 and setup/preview improvements #9107 with the final widget screens; rerun library/profile, picker/preview/save regressions and combined checks because both are outside the tested demo snapshot. Integrate #8185 before budget increment #8883 and Transactions #8481; integrate the saved-plan authorization follow-up #8535 with the final saved-widget behavior. Recheck dependency ancestry after rebasing and verify saved-filter, calculation, and budget compatibility together.
3. **Stage Wallet changes.** Follow the documented sequence #8468 → #8896 → #9046. Savi owns its rollout controls and the timing of enabling sync and chat changes. Retain the existing offline, conflict, first-sync, and compatible-client behavior when integrating.
4. **Resolve folder chat feedback.** #8896/#9046 report that shared reply filtering can suppress folder summaries/refusal reasons, and routing can fall back to a generic sentence. Verify the server-written response/routing correction and a real chat walkthrough before treating folder chat as complete. A generic reply is not proof that an action occurred.
5. **Verify on the release pairing.** Run required CI on the chosen revision and the relevant device walkthroughs. Include cancellation, save/reopen/refresh, profile isolation, empty data, recovery, and feature-specific Undo/conflict behavior. Record the tested platform and results; no cross-platform pass is inferred from one device.
6. **Complete the handoff record.** Use Savi's existing application and automatic deployment process. Record the official merged revision and runtime check once Savi completes its scheduled deployment, retaining the demo snapshot results separately; retain recipient access through Savi's established channels. Add the D5 demo link when the team uploads it.

## Partner delivery checklist

This checklist organizes the partner email and access handoff, which are distinct from README quality in the rubric. Savi retains operational ownership of the existing application; verify access with its designated recipient rather than transferring infrastructure to student accounts.

| Delivery item | Required action / current evidence |
| --- | --- |
| Application access | Use Savi's existing app and [official installation links](../README.md#access-the-system). Its pipeline deploys merged CE changes after the scheduled team PR merges; record the resulting revision and smoke test. |
| Use and management | Send the [user guide](../README.md), account/profile/entitlement prerequisites, expected walkthrough results, and [recovery steps](../README.md#recovery-and-data-management). |
| Future development | Send the [developer guide](../docs/developer-handoff.md), [version notes](#version-notes), dependencies, test commands, and integration work above. Confirm the recipient has private CE access. |
| Operational ownership | Already retained by Savi staff: GitHub, environments, secrets/provider access, deployment, and app distribution. Future contributors use the developer guide and Savi's existing access process. |
| Verification and demonstration | [README validation results](../README.md#final-delivery-validation) now include reported feature tests and observed current-head CI. The selected demo snapshot now has combined validation results; type/lint/backend assertion failures and skipped checks remain explicitly recorded. The team will upload the D5 demo later; the D4 recording stays labeled as historical. |
| Known limitations | Record technical limits, local-versus-cloud preferences, Undo boundaries, and tracked issues. Open PR status denotes pending Savi integration, while all latest team PRs remain in final scope. |
| Partner acknowledgment | Send the handoff email, then retain its date, recipient, and acknowledgment through the team's approved submission/private channel. No sent-email or final-acceptance record is claimed by this update. |

Suggested email order: **what is being handed over and which version → install/access → normal use → development/maintenance → known issues and remaining integration → request to confirm access**. Link to this repository's final submitted documentation revision and the agreed private CE release. This is a delivery outline; no email has been sent.

## Final documentation and handoff check

- Read the user guide as a first-time recipient: can the recipient identify what is available, where to access it, and how to complete and reverse the main operations?
- Follow the developer guide in a clean authorized checkout: check dependencies, start services, configure local sign-in, launch the app, and run the selected feature's focused tests. Record actual failures instead of silently changing the documented revision.
- Check link targets, command working directories, private-repository permissions, exact revisions, and the distinction between configuration sync, runtime health, and mobile distribution.
- Match the final demo to the rubric's partner/problem/product introduction, clear walkthrough, functionality/usability, and error-recovery behavior. The README supports these; it does not substitute for the graded video or partner email.
