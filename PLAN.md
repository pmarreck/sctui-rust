# PLAN

Completed work is retained in docs/PLAN_LOG.md; acceptance details live in docs/plan_context/.

## Verification backlog

- [ ] Implement the bounded real-PTY libghostty pilot and demonstrate all three mutation failures (context: docs/plan_context/terminal-pilot.md).
- [ ] Coordinate native runner and PR-check support, then replace the remaining inherited CI coverage with verified targets (context: docs/plan_context/ci-coverage.md).
- [ ] Obtain interactive confirmation of speaker-title playback, pause, resume, and exit behavior in the target terminals (context: docs/plan_context/terminal-pilot.md).

## Latest reconciliation

- [x] Verify the inherited workflow remains disabled and distinguish the passing Linux baseline from missing replacement coverage (context: docs/plan_context/ci-coverage.md; done 2026-12-02 17:48 EST; baseline bba1c7554d6e).
- [x] Retire obsolete missing-webhook and first-build blockers, preserve completed history, and retain the unimplemented terminal pilot (done 2026-12-02 17:48 EST; baseline bba1c7554d6e).
