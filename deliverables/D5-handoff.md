# D5 Handoff Record — Team 3

This record accompanies the updated [user README](../README.md) and [developer handoff](../docs/developer-handoff.md). **Final delivery is defined as the already-merged team work plus the current final team PRs below after Savi merges them together.** The team has confirmed this scope; Savi's internal scheduling accounts for the pending merges. Savi automatically deploys merged CE changes and its staff already manage production configuration, access, and application distribution. D5 retains the existing README requirements.

**Status captured:** December 7, 2026 (Toronto), using the team-confirmed handoff scope, CE source, PR verification reports, and current-head GitHub checks. Actual recorded validation is included in the [README](../README.md#final-delivery-validation). No new application tests or deployments were triggered for this documentation refresh; no partner email was sent.

## Implementation status

| Area | Observed source status | Handoff meaning |
| --- | --- | --- |
| Original generation, selection/save, library/refresh, and removal | #6593, #6598, #6586, #6602 merged | Available in source; verify the actual installed client/API pairing before claiming release availability. |
| Theme generation and confirmation improvements | #7727, #8394, #8460 merged | Follow capability, entitlement, and feature-flag requirements. |
| Calculations, budgets/forecasts, and Transactions views | #8185, #8883, #8481 open; budgets and Transactions depend on calculations | All are included in final delivery. Review feature snapshots before integration; preserve dependency order when Savi merges them. |
| Native refinement and saved-plan authorization | #6736 and #8535 open | Included in final delivery; awaiting Savi integration. |
| Wallet fields | #8326 open | The captured source catalog contains multiple fields, despite the older interest-rate-only PR title/description. |
| Wallet sync, folder reads, and folder changes | #8468, #8896, #9046 open | Included in final delivery in dependency order; Savi controls rollout and compatible clients. |
| Supporting hosted-MCP/trip test follow-up | #7732 open | Latest team test/documentation follow-up; adds no separate user-facing feature. |

Open status records integration timing. The agreed final scope includes these PRs; their captured functional results, failed/skipped checks, and the post-merge validation status are recorded in [Final Delivery Validation](../README.md#final-delivery-validation).

## Version notes

PR links identify Team 3's final changes. The full SHAs below pin the current PR submissions for reproducible pre-merge review. Final delivery combines them with the merged team baseline through Savi's normal integration process. The single combined SHA will exist after those merges and will be added with its validation results. A source tree's final commit message may concern other upstream work; the PR remains the contribution reference.

| Source snapshot | Reference | Full application revision |
| --- | --- | --- |
| Inspected current main baseline | [CE main](https://github.com/cheapreats/ce/tree/4b085d628d0654cb35eeff5a50c665e49518ec72) | `4b085d628d0654cb35eeff5a50c665e49518ec72` |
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

1. **Deliver the agreed PR set.** The latest team PRs in the version table, together with already-merged team work, define final delivery. Savi schedules the merges and automatically deploys the merged CE code using its existing environments. Keep source status accurate until integration finishes.
2. **Respect dependencies.** Integrate #8185 before budget increment #8883 and Transactions #8481; integrate the saved-plan authorization follow-up #8535 with the final saved-widget behavior. Recheck dependency ancestry after rebasing and verify saved-filter, calculation, and budget compatibility together.
3. **Stage Wallet changes.** Follow the documented sequence #8468 → #8896 → #9046. Savi owns its rollout controls and the timing of enabling sync and chat changes. Retain the existing offline, conflict, first-sync, and compatible-client behavior when integrating.
4. **Resolve folder chat feedback.** #8896/#9046 report that shared reply filtering can suppress folder summaries/refusal reasons, and routing can fall back to a generic sentence. Verify the server-written response/routing correction and a real chat walkthrough before treating folder chat as complete. A generic reply is not proof that an action occurred.
5. **Verify on the release pairing.** Run required CI on the chosen revision and the relevant device walkthroughs. Include cancellation, save/reopen/refresh, profile isolation, empty data, recovery, and feature-specific Undo/conflict behavior. Record the tested platform and results; no cross-platform pass is inferred from one device.
6. **Complete the handoff record.** Use Savi's existing application and automatic deployment process. Record the combined revision and resulting validation once the scheduled merges finish; retain recipient access through Savi's established channels. Add the D5 demo link when the team uploads it.

## Partner delivery checklist

This checklist organizes the partner email and access handoff, which are distinct from README quality in the rubric. Savi retains operational ownership of the existing application; verify access with its designated recipient rather than transferring infrastructure to student accounts.

| Delivery item | Required action / current evidence |
| --- | --- |
| Application access | Use Savi's existing app and [official installation links](../README.md#access-the-system). Its pipeline deploys merged CE changes after the scheduled team PR merges; record the resulting revision and smoke test. |
| Use and management | Send the [user guide](../README.md), account/profile/entitlement prerequisites, expected walkthrough results, and [recovery steps](../README.md#recovery-and-data-management). |
| Future development | Send the [developer guide](../docs/developer-handoff.md), [version notes](#version-notes), dependencies, test commands, and integration work above. Confirm the recipient has private CE access. |
| Operational ownership | Already retained by Savi staff: GitHub, environments, secrets/provider access, deployment, and app distribution. Future contributors use the developer guide and Savi's existing access process. |
| Verification and demonstration | [README validation results](../README.md#final-delivery-validation) now include reported feature tests and observed current-head CI. Combined post-merge verification awaits integration. The team will upload the D5 demo later; the D4 recording stays labeled as historical. |
| Known limitations | Record technical limits, local-versus-cloud preferences, Undo boundaries, and tracked issues. Open PR status denotes pending Savi integration, while all latest team PRs remain in final scope. |
| Partner acknowledgment | Send the handoff email, then retain its date, recipient, and acknowledgment through the team's approved submission/private channel. No sent-email or final-acceptance record is claimed by this update. |

Suggested email order: **what is being handed over and which version → install/access → normal use → development/maintenance → known issues and remaining integration → request to confirm access**. Link to this repository's final submitted documentation revision and the agreed private CE release. This is a delivery outline; no email has been sent.

## Final documentation and handoff check

- Read the user guide as a first-time recipient: can the recipient identify what is available, where to access it, and how to complete and reverse the main operations?
- Follow the developer guide in a clean authorized checkout: check dependencies, start services, configure local sign-in, launch the app, and run the selected feature's focused tests. Record actual failures instead of silently changing the documented revision.
- Check link targets, command working directories, private-repository permissions, exact revisions, and the distinction between configuration sync, runtime health, and mobile distribution.
- Match the final demo to the rubric's partner/problem/product introduction, clear walkthrough, functionality/usability, and error-recovery behavior. The README supports these; it does not substitute for the graded video or partner email.
