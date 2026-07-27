# Power Automate Desktop Intern Assignment — Execution Plan

**Deadline:** 48 hours (goal: finish in ~6–8 hours of actual work, not 48)
**Deliverables required:** Working PAD flow (Main + 3 subflows), config files, test evidence (screenshots), short screen recording, documentation

---

## Guiding principle
Build the *thinnest possible version that satisfies every literal requirement* first. Polish only after all three subflows run end-to-end once. Do not perfect Subflow 1 before Subflow 2 exists — get a skeleton of all three wired together ASAP, then harden.

---

## Phase 0 — Setup (30 min)
- [ ] Confirm PAD Desktop is installed + signed in, Chrome installed.
- [ ] Create 2–3 dummy Chrome profiles (different Google accounts or at least different local profile names) so "select correct profile among several open ones" is actually testable.
- [ ] Create the output folder structure: `/Assignment/Output/`, `/Assignment/Config/`, `/Assignment/Logs/`, `/Assignment/Screenshots/`.
- [ ] Create one Google Sheet + one target Google Doc-creation flow decision (UI automation vs API — **decision: UI automation**, no OAuth setup needed, faster).
- [ ] Note down: which AI tool page will receive the prompt (e.g. chat.openai.com / claude.ai / gemini) — needs a stable, scriptable UI (avoid ones with frequently-changing selectors if possible).

## Phase 1 — Skeleton wiring (1 hr)
- [ ] Create Main flow.
- [ ] Create 3 empty subflows with Input/Output params defined (per design doc): `SUB_SelectChromeProfile`, `SUB_AttachAndVerifyTab`, `SUB_ExecutePromptAndSaveOutput`.
- [ ] Wire Main → calls all 3 in sequence with dummy pass-through logic (e.g. hardcoded `Success = True`) just to prove parameter passing works.
- [ ] Run once end-to-end (even with fake logic) to validate the skeleton compiles and outputs flow through correctly.

## Phase 2 — Subflow 1: Chrome profile selection (1.5–2 hrs)
- [ ] Read & parse `Local State` JSON to map email → profile directory name.
- [ ] Launch Chrome with `--profile-directory=`.
- [ ] Loop/wait to confirm the new window opened (don't just sleep — poll process/window list).
- [ ] **Test:** open 2 other Chrome profiles manually first, then run — confirm it launches the *right* one, not an existing window.

## Phase 3 — Subflow 2: Tab attach + URL verification (1.5 hrs)
- [ ] Attach to the launched Chrome instance specifically (not "any Chrome window").
- [ ] Navigate or find existing tab matching target URL pattern.
- [ ] Verify match before returning `TabVerified = True`.
- [ ] **Test:** run with target URL tab already open AND with it closed — both paths must work.

## Phase 4 — Subflow 3: Prompt, wait, extract, save (2–2.5 hrs)
- [ ] Only proceed if `TabVerified` is true (hard guard).
- [ ] Type prompt into input field, submit.
- [ ] Poll-based wait for response completion (compare response text across polls, not fixed delay).
- [ ] Extract response text.
- [ ] Save: local `.txt` file + screenshot into Output folder.
- [ ] Create Google Doc with response (UI automation: new doc → paste → rename).
- [ ] Add result row to Google Sheet (UI automation: open sheet → click cell → type → save).
- [ ] **Test:** run full flow once, verify all 3 outputs (file, Doc, Sheet row) actually land correctly.

## Phase 5 — Error handling & logging pass (1 hr)
- [ ] Wrap risky sections in `On block error` in each subflow.
- [ ] Central `log.txt` — append line on every failure with timestamp + subflow name + error.
- [ ] Main flow: check each subflow's `Success` output, short-circuit and log clearly if any step fails.
- [ ] **Test:** deliberately break one thing (wrong email, wrong URL) and confirm it fails *cleanly* with a logged reason, not a crash.

## Phase 6 — Evidence & packaging (1 hr)
- [ ] Full clean run from scratch (all Chrome closed) — this is the run you screen-record.
- [ ] Screen recording: show flow triggering, correct profile launching among decoys, tab verification, prompt typed, response saved, Doc + Sheet updated.
- [ ] Screenshots: Main flow canvas, each subflow's actions, Input/Output tab of each subflow, final output folder contents, Google Doc result, Sheet row.
- [ ] Export the `.msapp`/flow package + any config file (e.g. a simple `config.json` with email/URL/prompt so it's not all hardcoded — bonus point for "practical product thinking").
- [ ] Write short README: what each subflow does, how to run it, known limitations.

## Phase 7 — Submit
- [ ] Zip: flow export + config + screenshots + recording + README.
- [ ] Submit before deadline with buffer time in case of upload issues.

---

## Time budget summary
| Phase | Time |
|---|---|
| 0. Setup | 0.5 hr |
| 1. Skeleton | 1 hr |
| 2. Subflow 1 | 2 hr |
| 3. Subflow 2 | 1.5 hr |
| 4. Subflow 3 | 2.5 hr |
| 5. Error handling | 1 hr |
| 6. Evidence/packaging | 1 hr |
| 7. Submit | 0.5 hr |
| **Total** | **~10 hrs** (fits comfortably in 48 hrs, leaves slack for debugging) |

## Biggest risk points (watch these)
1. **Selector fragility** on the AI chat page — UI can change layout; pin selectors early and re-check after any page reload.
2. **"Wait for response to finish"** — don't use a fixed delay; poll and compare text, or the flow will look unreliable in the recording.
3. **Multiple Chrome windows/profiles open simultaneously** — test this explicitly, it's the one requirement most likely to silently fail.
4. **Docs/Sheets via UI automation** — slower to script than API, but avoids OAuth setup; budget real time for it in Phase 4.

---

*Say "go" when ready to start Phase 0/1, or tell me which phase to jump into first.*
