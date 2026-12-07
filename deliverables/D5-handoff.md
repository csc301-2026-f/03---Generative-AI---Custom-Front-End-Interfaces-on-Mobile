# D5 Handoff Record — Team 3

This record accompanies the updated [user README](../README.md) and [developer handoff](../docs/developer-handoff.md). It separates the current implementation snapshot, unresolved integration/release work, and partner delivery from the historical D4 submission. D5 uses the existing README requirements; these checklists organize the handoff rather than introduce additional course requirements.

**Status captured:** December 7, 2026 (Toronto), using CE source and GitHub PR metadata. This documentation refresh did not deploy the application, build a new installer, run application test suites, or send the partner email. Those actions are not implied by the source review.

## Implementation status

| Area | Observed source status | Handoff meaning |
| --- | --- | --- |
| Original generation, selection/save, library/refresh, and removal | #6593, #6598, #6586, #6602 merged | Available in source; verify the actual installed client/API pairing before claiming release availability. |
| Theme generation and confirmation improvements | #7727, #8394, #8460 merged | Follow capability, entitlement, and feature-flag requirements. |
| Calculations and Transactions views | #8185 and #8481 open; #8481 targets the calculation branch | Run the matching feature snapshot. The captured Transactions head includes the captured calculation head, but a later calculation update requires another dependency check. |
| Native refinement and saved-plan authorization | #6736 and #8535 open | Separate review/integration work; do not describe the security follow-up as merged. |
| Wallet fields | #8326 open | The captured source catalog contains multiple fields, despite the older interest-rate-only PR title/description. |
| Wallet sync, folder reads, and folder changes | #8468, #8896, #9046 open | Three stages with flags and compatible clients; current PRs describe production rollout as disabled. |

At capture, GitHub reported merge conflicts for #8185, #6736, #8326, #8468, and #9046. This is an integration task, not a reason to claim those features are absent from their own snapshots. Check the live PR state again before integrating.

## Version notes

PR links identify Team 3's changes. The full SHAs below identify complete reproducible source trees; their final commit message may concern other upstream work. These are inspected source snapshots, not a newly certified combined D5 release.

| Source snapshot | Reference | Full application revision |
| --- | --- | --- |
| Inspected current main baseline | [CE main](https://github.com/cheapreats/ce/tree/4b085d628d0654cb35eeff5a50c665e49518ec72) | `4b085d628d0654cb35eeff5a50c665e49518ec72` |
| Custom calculations | [#8185](https://github.com/cheapreats/ce/pull/8185) | `9f6390c1c87736b5c65497a1bf9268cdf0dcb5a0` |
| Custom Transactions views | [#8481](https://github.com/cheapreats/ce/pull/8481) | `dfaa16c66d2db03f3acb0171f2079fed679b82e0` |
| Saved-widget refinement and questions | [#6736](https://github.com/cheapreats/ce/pull/6736) | `d78cfcd4dda8fa9ce4fccddb6f581fe9b2e284ca` |
| Saved-plan authorization follow-up | [#8535](https://github.com/cheapreats/ce/pull/8535) | `ab67469212c52e030b0f16f84796e79e61870fea` |
| Wallet account fields | [#8326](https://github.com/cheapreats/ce/pull/8326) | `fa94090f60cb7487e2e4e606097e55837d60ae40` |
| Personal Wallet layout sync | [#8468](https://github.com/cheapreats/ce/pull/8468) | `46edf8fd5082ffc38383b91a4f224b37bfdd92e2` |
| Read synced Wallet folders | [#8896](https://github.com/cheapreats/ce/pull/8896) | `ed3947b04d5e51dfdd1dd5bb69bfde21e025aeab` |
| Confirmed folder changes | [#9046](https://github.com/cheapreats/ce/pull/9046) | `436969bee478b22486dc90013f515b2abed51974` |

The folder dependency comparisons at capture show #8896 includes the captured #8468 head and #9046 includes the captured #8896 head. GitHub currently reports #9046's base as `main`, although its description lists the dependency chain. Preserve the required behavior and recheck ancestry after rebasing; the base label alone does not demonstrate integration readiness.

For the inspected merged baseline:

```bash
git clone https://github.com/cheapreats/ce.git ce-handoff
cd ce-handoff
git fetch origin
git switch --detach 4b085d628d0654cb35eeff5a50c665e49518ec72
```

To inspect calculations instead, from that clean CE clone:

```bash
git fetch origin pull/8185/head
git switch --detach 9f6390c1c87736b5c65497a1bf9268cdf0dcb5a0
```

For another open feature, fetch `pull/<PR number>/head` and detach at its full revision in the table. Verify with `git rev-parse HEAD`. Use that checkout's API, mobile bundle, dependency lockfiles, and setup documentation together. Create a descriptive branch when making changes; do not combine all feature snapshots through an unreviewed merge.

The [D4 release](https://github.com/cheapreats/ce/releases/tag/D4-team3), [D4 submission](D4.md), and [D4 verification](D4-verification.md) retain their original revisions and results. This table does not replace the D4 tag or retroactively certify it.

## Partner feedback and product changes

| Documented feedback or need | Implementation response | What the handoff preserves |
| --- | --- | --- |
| Clearer user flow and visible feedback after actions | Confirmation/design selection work in [#8394](https://github.com/cheapreats/ce/pull/8394), [#8460](https://github.com/cheapreats/ce/pull/8460); see the [earlier review](D2/iteration-02-review.md) and [product evolution](D3/product-evolution.md) | Scope and preview before saving; distinct save states, cancellation, retry, and recovery instructions. This is not a new claim of final partner acceptance. |
| Reuse the existing Savi application instead of isolated generated screens | Shared native widget contracts and library in [#6586](https://github.com/cheapreats/ce/pull/6586), reused by later feature PRs | Code map, persistence boundaries, native-component allowlists, and compatible older-client behavior. |
| Ralph's Wallet design review: sync first, then let Ask Savi read and propose changes | [#8468](https://github.com/cheapreats/ce/pull/8468) → [#8896](https://github.com/cheapreats/ce/pull/8896) → [#9046](https://github.com/cheapreats/ce/pull/9046) | Corrected feature mapping, separate flags, explicit confirmation, offline/conflict behavior, and unresolved rollout decisions. |
| A future contributor must work without student-held setup knowledge | Ordered [developer setup](../docs/developer-handoff.md#first-start), code map, scoped tests, and operations | Savi-owned access/configuration channels and concrete checkpoints, rather than requiring a student to provide each build or explain the environment. |

## Integration and release work

1. **Select the partner-approved delivery scope.** Keep merged main separate from experimental/open features. Resolve the listed PR conflicts and required reviews/checks before describing the whole feature set as integrated.
2. **Respect dependencies.** Integrate calculations before custom Transactions views and test saved-filter/calculation compatibility together. The captured Transactions snapshot includes the current calculation snapshot; recheck this after either head changes. Assess #8535's authorization follow-up against the selected saved-definition path before release.
3. **Stage Wallet changes.** Complete personal layout sync before folder reads, then confirmed folder changes. The PRs document Ralph's requirement to prove sync in production first. Confirm first-sync handling of an existing, different device layout and the rollout audience with Savi; these remain proposed decisions in #8468. Do not enable folder changes merely because documentation lists the feature.
4. **Resolve folder chat feedback.** #8896/#9046 report that shared reply filtering can suppress folder summaries/refusal reasons, and routing can fall back to a generic sentence. Verify the server-written response/routing correction and a real chat walkthrough before treating folder chat as complete. A generic reply is not proof that an action occurred.
5. **Verify on the release pairing.** Run required CI on the chosen revision and the relevant device walkthroughs. Include cancellation, save/reopen/refresh, profile isolation, empty data, recovery, and feature-specific Undo/conflict behavior. Record the tested platform and results; no cross-platform pass is inferred from one device.
6. **Package and deliver.** Identify the actual API environment/revision and installable client/build link, runtime, access/entitlements, enabled flags, and sample-data procedure. Verify them as a recipient, then complete partner delivery below.

## Partner delivery checklist

This checklist organizes the partner email and access handoff, which are distinct from README quality in the rubric. Savi retains operational ownership of the existing application; verify access with its designated recipient rather than transferring infrastructure to student accounts.

| Delivery item | Required action / current evidence |
| --- | --- |
| Application access | Official production storefront links are provided in [application access](../README.md#access-the-system). Attach the actual tested installation/distribution link and backend pairing for the agreed D5 feature scope; no matching standalone D5 artifact is identified in the reviewed materials. The [developer route](../docs/developer-handoff.md#first-start) is documented. |
| Use and management | Send the [user guide](../README.md), account/profile/entitlement prerequisites, expected walkthrough results, and [recovery steps](../README.md#recovery-and-data-management). |
| Future development | Send the [developer guide](../docs/developer-handoff.md), [version notes](#version-notes), dependencies, test commands, and integration work above. Confirm the recipient has private CE access. |
| Operational ownership | Confirm Savi administrators can access GitHub, Railway, EAS/store distribution, and provider configuration. Exchange any required credentials privately; include no secret values in the README or email attachments. |
| Verification and demonstration | Record the installed client/API versions, test date/platform, smoke-test outcome, and current demo link. Keep D4 footage labeled as historical; verify any final D5 video against the actual delivered build. |
| Known limitations | State open/unreleased features, calculation/currency limits, local-versus-cloud preferences, Undo boundaries, and the unresolved folder/rollout issues relevant to the delivered scope. |
| Partner acknowledgment | Send the handoff email, then retain its date, recipient, and acknowledgment through the team's approved submission/private channel. No sent-email or final-acceptance record is claimed by this update. |

Suggested email order: **what is being handed over and which version → install/access → normal use → development/maintenance → known issues and remaining integration → request to confirm access**. Link to this repository's final submitted documentation revision and the agreed private CE release. This is a delivery outline; no email has been sent.

## Final documentation and handoff check

- Read the user guide as a first-time recipient: can the recipient identify what is available, where to access it, and how to complete and reverse the main operations?
- Follow the developer guide in a clean authorized checkout: check dependencies, start services, configure local sign-in, launch the app, and run the selected feature's focused tests. Record actual failures instead of silently changing the documented revision.
- Check link targets, command working directories, private-repository permissions, exact revisions, and the distinction between configuration sync, runtime health, and mobile distribution.
- Match the final demo to the rubric's partner/problem/product introduction, clear walkthrough, functionality/usability, and error-recovery behavior. The README supports these; it does not substitute for the graded video or partner email.
