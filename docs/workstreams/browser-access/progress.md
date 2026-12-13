# Browser access (Agent 4) - progress and handoff

Checkpoint: C4 on `feature/browser-access`, worktree `/Users/vivianyang/Motif-browser-access`, base `1e94ede`. Never push. Owner: Agent 4 (this workstream only). Owned files: `extensions/motif/**` (thin glue only), `src/features/browser-access/**` (all logic and tests), this folder.

Checks to run per chunk: `npx vitest run src/features/browser-access`, `npx tsc --noEmit` (root), `npx tsc -p extensions/motif --noEmit` (extension glue, own tsconfig and owned `chrome.d.ts`; the root tsconfig does not include `extensions/`). Extension build: `npx vite build --config extensions/motif/vite.config.ts`. Machine probe (chunk 7) uses an owned harness and is labelled 'not the real session' in all evidence.

## State
- Reasoning revision 2 written (`reasoning.md`) after revision 1 (c960af6) was BLOCKED. State: `planned` - awaiting a fresh independent reasoning review of revision 2. No product code exists; do not start code until a reviewer records an explicit verdict here.
- `session-hooks.patch` (hooks 1-3, additive, for Agent 3 to apply to session.ts/types.ts; NOT applied here). Checked in a scratch copy outside the repo: `git apply --check` clean on `1e94ede`, `tsc --noEmit` clean, 7 new tests pass; full suite shows 7 failures that also exist on the unmodified base (`session.conflicts.test.ts` x4, `CalibrationPreparation.test.tsx` x3). It still needs independent review before Agent 3 applies it.
- Last passing checkpoint commit: none for this workstream. Code changes: none. Uncommitted work: none after the design commit.
- Running processes: none (probe browsers closed). Other worktrees untouched.

## Implementation log (newest last)

- Reasoning rev 2 APPROVED (independent reviewer). Implementing chunks 1-7 only; chunk 8 (real session) waits for Agent 3 applying `session-hooks.patch`.
- P1 fix to the patch done (`6116e2b`): Pause survives scope switches and sink attach/detach; unchanged sink is a no-op; 17 patch tests (gesture and assisted); still needs Agent 3's independent review.
- Chunk 1 DONE (`f9e34bc` protocol/origins, `2bb8981` manifest/csp/grant-camera, `ffaecfe` extension build + smoke). Assets copied from the main checkout into gitignored `public/`. Early build-and-boot smoke: whole app boots in the extension under CSP, 0 violations, 0 errors, nothing left the extension.
- Chunk 2 DONE (`c0df924` worker, fake chrome).
- Chunks 3-5 DONE: port (`c17a629`), host/dispatch/lock (`9802070`), controller + stand-in session (`e9ea4b8`), built-output test (`dist` test commit), card + executor seam (`bd2b0dc`, `f160755`). Stand-in session `toy-session.ts` is NOT the real MotifSession; it mirrors the patch semantics for tests and the probe.
- Notes (reviewer condition 5): a cancelled pending hold bumps the input epoch, so a legitimately executing first scroll can be reported `invalidated`. Conservative by design, not a bug.
- Known limitations recorded: (a) docked-window fallback (fallback 1) needs a window choice because `lastFocusedWindow` may be the Motif window itself; not built. (b) A network blip or session expiry ends browse (fail closed). (c) Worker drops the binding if a command arrives while the page is loading.
- Chunk 6 DONE (`bd2b0dc`, `f160755`). Chunk 7 DONE (probe harness build, machine probe). Chunks 1-7 complete; chunk 8 (real session) NOT started: it needs Agent 3 to apply `session-hooks.patch` (after independent review) and provide the care client/mount/build hooks.
- Last passing state: see "Final checks" below. Working tree clean after the final docs commit.

## Review record
| Revision | Reviewer | Verdict | Findings and fixes |
| --- | --- | --- | --- |
| 1 (c960af6) | independent reviewer | BLOCKING | B1 Pause unreachable in browser scope; B2 extensions/** not typechecked or tested; B3 chunk 7 depended on hooks from chunk 8; B4 worker fail-closed gaps; B5 camera grant fallback opened sidepanel.html in a tab. Plus non-blocking items. All addressed in revision 2 (reasoning section 11). |
| 2 | pending | pending | - |

## Evidence so far (scratchpad probes, not repository code)
Chrome for Testing 153.0.8010.12 (Playwright cache `chromium-1243`; Playwright 1.64.1 in node_modules expects revision 1248 which is not installed, so the probe used `executablePath` with 1243). Findings V1-V6 and unverified U1-U5 are tabulated in `reasoning.md` section 2. In short: extension page runs the pinned MediaPipe 1.1.1 with local model/WASM under `wasm-unsafe-eval`; MediaPipe telemetry was refused by `connect-src 'self'`; scripting scroll and `tabs.goBack` work; the real side panel, its visibility semantics and camera prompting are not yet observed. The real webcam was not opened.

## Environment notes
- Installed here: `/Applications/Google Chrome.app` 155.0.8059.84 (branded; the `--load-extension` switch is not usable there), Chrome for Testing 153 in the Playwright cache. Nothing installed by this workstream.
- This worktree has no `public/models`, `public/mediapipe`, `public/runtime-assets.json` (gitignored). The main checkout has them; building the extension needs `npm run setup:assets` (network approval) or a copy. `node_modules` is a symlink; do not run npm install or edit package.json/lockfile.

## Next actions (ordered)
1. Independent reviewer reads the five project documents, the canonical skill, `reasoning.md` revision 1, `src/care/browser-contract.ts`, `src/care/client.ts` (epoch semantics) and records a verdict above. Resolve blockers; any substantive change gets re-reviewed.
2. Agent 3 reviews and applies `session-hooks.patch` (hooks 1-3) and answers hooks 4-8 (care client access, mount, build script, 400 px layout). Chunks 1-7 do not depend on them; only chunk 8 (real-session proof) does.
3. After chunk 1, run the early build-and-boot smoke (copy `public/models`, `public/mediapipe`, `public/runtime-assets.json` from `/Users/vivianyang/Motif/public` if present; no npm install). Implement chunks in order (reasoning section 8), committing each small verified chunk with a one-line subject.
4. Independent testing review after chunk 4 and chunk 7; then integration evidence with Agent 3.

## Human-pending (never claim)
Load the built extension via chrome://extensions > Developer mode > Load unpacked (Chrome 155); open the side panel with the toolbar icon; observe camera prompt in the panel; confirm the panel keeps tracking across tab switches and stops when minimized/closed; allow one site through the helper form; real gesture selects Scroll, Back works, Return shows the correct paired participant, and a request sends; no second tracker open in the localhost web app.

## Final checks for chunks 1-7 (implementer runs; NOT independent verification)
- `npx tsc --noEmit` clean. `npx tsc -p extensions/motif --noEmit` clean.
- `npx vitest run src/features/browser-access`: 11 files, 229 tests pass (protocol, origins, manifest/CSP, grant-camera, fake chrome worker, port, controller incl. cross-account and tab events, dispatch/latency, lock, built-output test, card). Whole repo `npx vitest run`: 786 pass, 7 fail; the same 7 fail on the unmodified base (`session.conflicts.test.ts` x4, `CalibrationPreparation.test.tsx` x3); none are in this workstream.
- Build: `npx vite build --config extensions/motif/vite.config.ts --configLoader runner` (output `extensions/motif/dist`, gitignored). Needs gitignored `public/models`, `public/mediapipe`, `public/runtime-assets.json`; they were copied here from `/Users/vivianyang/Motif/public` (no npm install, no setup:assets). Without them `dist.test.ts` is skipped and the build fails its asset step.
- Smoke (after build): `node extensions/motif/scripts/smoke.mjs` 9/9 (whole app under extension CSP, zero violations, camera grant page refused by the worker, panel page accepted).
- Probe: `npx vite build --config extensions/motif/vite.config.ts --mode probe --configLoader runner` then `node extensions/motif/scripts/probe.mjs` 24/24. NOT THE REAL SESSION (stand-in scan list; Space dispatched as an event; the harness page is a background tab). Proves in real Chrome for Testing 153: real manifest + worker + port + controller scroll a real page (0 -> 540 -> 1080 -> 540), Back, Pause, Return, request tile once, tracking loss/other origin/person change end control, forged command refused, web page cannot message the worker, second runtime copy refused by Web Lock, two-window bind consistent. Could NOT prove: gestures, the real side panel, true visibility, real camera prompt, optional-permission prompt (U3).
- Patch hooks 1-3 for Agent 3: `session-hooks.patch` (17 tests in a scratch copy; needs independent review before applying).

## Hooks left for chunk 8
Agent 3: review/apply `session-hooks.patch`; provide the shared `CareClient` (use `identityFromCare`); mount `BrowserAccessProvider` + `BrowserControlsPanel` in the extension entry (`extensions/motif/src/sidepanel.tsx` currently mounts `App` only); build a session adapter implementing `BrowserHostSession` from MotifSession (`getHostState` from snapshot scope/tracking/hidden/camera/scan.paused/stage); add `build:extension` script; participant request tiles (`request:*`) in the scan lists; layout at ~400 px. Then: create the controller with `createBrowserCommandPort`, `createPortHost`, acquire `acquireRuntimeLock` before starting the tracker, wire `visibilitychange`/`pagehide`/`freeze` to `controller.notifyHidden()`, and run the same scenarios through the real session.

## Tester follow-up (after independent testing: software-verified, 1 required fix, gaps)
- FIXED (`b4f9f2c`): a synchronously throwing transport ("Extension context invalidated.") made `port.execute` reject and `port.release()` throw, so the controller could not return to messages. The port now wraps every send, `execute` always resolves to a rejected `worker-unavailable` result, `release` never throws, and the controller also catches any stray failure in `onRequest`. Regression tests: sync-throwing transport at port level (execute, release, bind, bind-abort) and controller level (no `unhandledrejection`, `returnToCommunication` still called).
- Gap tests added (`50e6475`): worker deadline after each of the six awaited steps (scroll and Back) plus late action reports the truth; `release()` and tab removed/replaced/activated away/navigated/permission removed/Return while a scroll is in flight resolve it `invalidated`; strict A to B checks (epoch bump: one residual in-flight scroll, nothing after, B scrolls only after choosing Browse again; same-epoch participant change refused with `identity-changed`, nothing executed); direct `notifyHidden`; synchronous `port.invalidate()` in `onFailClosed` with a manual defer queue. Mutants checked: no sync-safe transport (4 tests fail), no sync invalidate (1), no last deadline check after `permissions.contains` (2).
- Patch tests extended (session-hooks.patch, still NOT applied; 23 tests in a scratch copy): step-idle fallback keeps scope, stage change resets scope, `useAssisted` rebuild starts in communication, epoch bumps for enter/return/new sink/hidden on and off/pause/resume/cancelled hold, a completed selection does not bump, browser and Browse ids rejected in the wrong scope. Seven mutants of session.ts each fail at least one test. Trailing blank line fixed; `git apply --check --whitespace=error` clean.

## PR 12 follow-up on the bound window

On `e2bd78f`, Scroll and Back still ran after the bound tab moved to another window and remained active. The worker now rejects either command and clears the binding. The fix and regression tests are on `fix/browser-bound-window` (revision 2, section 7, case 4).

Root `tsc --noEmit` passed. Independent review approved the fix and verified `vitest run src/features/browser-access` (258/258), `tsc -p extensions/motif --noEmit` and `vite build --config extensions/motif/vite.config.ts --configLoader runner`. Real session integration and browser checks remain pending.
