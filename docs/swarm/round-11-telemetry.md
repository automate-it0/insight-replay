# Swarm Telemetry — Round 11 / 15
**Skill:** swarm-extension (repo-native agents — `scripts/insight-swarm/`) · Agents: dead-code detector + classify verifier
**Date:** 2026-11-23

## Phase 1 — audit
- `r11-dead-code.py`: import-graph scan over `src/` found 10 fully-dead exported
  symbols (referenced by zero importers) and 34 exported symbols used only
  inside their own module (over-exported).
- `r11-classify.py` corpus-wide verification confirmed every DELETE target has
  zero references repo-wide (docs-only mentions excluded) before patching.

## Phase 2 — surgical patches
1. **DELETE-SYM (10 symbols):** `admin-radar.ts` (`__isAllowlistConfiguredForTests`,
   `getRadarStatus`), `api.ts` (`deviceIcon`), `audit.ts` (`VerifiedAuditEntry`,
   `IntegrityReport`), `crypto.ts` (`constantTimeEqual`), `pow.ts`
   (`deletePoWChallenge`), `request-signer.ts` (`REQUEST_SIG_CLOCK_SKEW_MS`),
   `security-alerts.ts` (`_securityAlertsInLastMinute`), `session.ts`
   (`requireAuth`) — dead blocks removed including their JSDoc.
2. **DE-EXPORT (34 symbols):** the `export` keyword dropped from module-private
   types/consts/helpers across 13 files (audit, crypto, db-encryption,
   observability, pow, project-auth, request-signer, route-guards, ssrf-guard,
   track, store/app, live-tab-helpers, recording-player-helpers) — the public
   API surface shrinks to what is actually consumed.
3. **Cascade cleanup:** `IntegrityReport` re-inserted as module-private (it IS
   used internally by `verifyAuditIntegrity()`); `crypto.ts` dead
   `generateSecret` + orphaned `timingSafeEqual` import removed;
   `db-encryption.ts` three dead envelope functions + their now-dead private
   consts (`DEK_LENGTH`, `MASTER_KEY`, `ENVELOPE_PREFIX`, `ENVELOPE_PART_COUNT`)
   removed and the stale JSDoc in `resolveSessionSecret()` corrected.
4. **Orphan files:** `src/hooks/use-toast.ts` + `src/hooks/use-mobile.ts`
   (shadcn scaffolds, 344 lines, never imported anywhere — README/context-map
   tree lines updated accordingly). `file-integrity.ts` survived the orphan
   report — it is dynamically imported by `instrumentation.ts:75`.
5. `src/app/global-error.tsx`: unused `Button` import removed (TS6133).

## Verification
- `bunx tsc --noEmit`: **0 errors under `src/`** (the 5 remaining errors are the
  known `mini-services/live-service` env errors, unchanged from baseline).
- `bunx eslint src/` (no new warnings introduced by the de-exports).

Net: 784 lines deleted, 78 added (−706 net), zero behaviour change (all removed
code was unreachable from any entry point or test).
