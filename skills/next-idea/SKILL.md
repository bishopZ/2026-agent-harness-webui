---
name: next-idea
description: >-
  Select the next highest priority idea from repo files, execute the next
  lifecycle phase for that idea, and put the result in review. At Build, run
  every task up to the next checkpoint, then put the checkpoint in review.
---

Select the next highest priority idea and execute the next lifecycle phase for that idea. At Build, the unit of work is not one task: it is every task up to the next checkpoint.

Do not use Trello. Use only files in this repo.
Follow the initiative and idea system in this repo.
Treat SYSTEM_OVERVIEW.md as the source of truth for process.
Use IDEA_LIFECYCLE.md for lifecycle stages, gates, and templates.
Use [`docs/priorities-registry.md`](../../docs/priorities-registry.md) and root `priorities.json` as the registry.

If the task is to take the next idea, prioritize, or choose what to work on without a named idea:
- Read `priorities.json` for initiative `tier`, `lastWork`, project `priority`, and idea `priority` / `lifecycle` / `notes`.
- Read PRIORITIZATION.md and apply its selection method.
- Do **not** select ideas whose `lifecycle` is `In Review`, `On Hold`, `Done`, or `Dropped`.
- **Build** ideas follow the same rule: `lifecycle: "Build"` means the next action is an **agent-run task** — the idea is eligible, and you run every task from there to the next checkpoint; `lifecycle: "In Review"` means it is waiting on the client at a checkpoint — do not select. An *upcoming* checkpoint later in the plan does **not** block the tasks before it. See PRIORITIZATION.md **What counts as blocked** and `docs/priorities-registry.md` **`lifecycle` is the eligibility signal**.
- **Execute the top-scored eligible idea. Do not silently substitute a different, easier one** because the top pick looks hard, needs a build you cannot run locally, or sits at Build. If you have a real reason to deviate from the computed top pick, record that reason in **that idea's `notes`** — never just skip it in chat.
- To **resume** an idea after rolling back (earlier artifacts set to **Draft** again), set `lifecycle` to a non-blocked working stage (for example **Brief**), not **In Review**. Otherwise the idea stays blocked for next-work selection even though files look unfinished.

After selection, complete work. Do not stop at selection.
- **Determine which phase to execute (mandatory).** Do **not** infer this only from `lifecycle` in `priorities.json`, from the newest file in the idea folder, or from which stage sounds “furthest along.” Those shortcuts skip stages when files were created out of order.
- **Artifact-first gate (default product lifecycle).** Under `initiatives/[Initiative]/[Project]/[Idea]/` (flat — no `projects/` container), walk stages in the order defined in `IDEA_LIFECYCLE.md` at the repo root. Honor project overrides from that idea’s `00-how-to-use.md` or `PROCESS.md` when present. Honor a **Waiver: skip Pressure Test** line in that idea’s `notes` in `priorities.json` (see IDEA_LIFECYCLE.md).
  - **Brief:** `01_brief.md`
  - **Pressure Test:** `02_pressure_test.md` (skip if waiver applies)
  - **Research:** `02_market_research.md` (and `02b_customer_discovery.md` when IDEA_LIFECYCLE.md expects Part 2 before PRD; if unsure, follow IDEA_LIFECYCLE.md for that initiative type)
  - **PRD:** `03_prd.md`
  - **Design:** `04_design.md`
  - **Build / later stages:** follow IDEA_LIFECYCLE.md naming for that idea. When the build produces a finished deliverable (a document, report, or asset), place it in that idea’s `outputs/` folder under the project path - not in `sources/`. Working files and drafts stay in `05_build/`. For software work, use the project’s optional `repo/` submodule when present (see `SYSTEM_OVERVIEW.md`). Link the output from `history/done-history.md` when the idea completes.
  - For **each required stage in order:** if the artifact file is **missing**, or its YAML front matter has **`status: Draft`** (case-insensitive), **stop** and execute **that** phase now (create or revise the artifact and move **that** stage to review when done). **Do not** create or extend a **later** stage while an **earlier** required stage is missing or still Draft.
  - If front matter has no `status` field, treat the file as **not Draft** for this gate only when you have no signal it is unfinished; if `notes` clearly say earlier work is not approved, prefer the artifact scan and the explicit notes over a vague lifecycle.
- **Invalid lifecycle.** `Draft` is **not** a valid **idea** lifecycle in `SYSTEM_OVERVIEW.md`. If somehow present, treat it as **undefined for phase choice** and rely on the artifact scan above. Ask in chat if you cannot reconcile registry vs files.
- If artifact scan and `priorities.json` disagree (for example the entry says Design but Brief is still Draft), **follow the artifact scan** for what to do this session. Say briefly in chat that the registry may need a manual sync after approval.
- **At Build, run to the next checkpoint.** With an approved `05_build_plan.md`, start at the first unfinished task and run every task up to the next checkpoint. Tasks are agent-run and checkpoints are client-run. Do not stop, ask for a review, or set `In Review` because a task is finished. If a task needs a client-run step, or the run has to end early, follow `IDEA_LIFECYCLE.md` Stage 6 **Where to stop**. When every checkpoint has cleared, the next phase is the Build Review (6c).
- If the idea is thin, do Elaboration before Brief as required by IDEA_LIFECYCLE.md.
- Produce concrete output in repo files, not only chat text.

Do not substitute a narrative report for phase work.
- Never create a standalone file whose purpose is to document selection, scoring, tie-breakers, or a "next idea report" (for example `next-idea-report-*.md` or any similar summary-only artifact).
- A scoring table or "winner" write-up is not deliverable output. Put a short outcome summary in the chat message only after files and registry updates are done.
- If phase work is blocked (missing inputs, approval needed, or nothing eligible to select), say so in chat. Do not write a repo markdown file to explain that. Only update `priorities.json` or other existing process files when the system actually calls for it.
- **A slice that needs a capability your environment lacks is NOT "blocked" — it is a split-execution hand-off.** Your shell is Linux with Node and Python but no Apple/Xcode/iOS/MLX/GPU/camera/browser When a slice needs one of those: (1) author everything authorable in `repo/` (real source, config, files — untested-because-unbuildable is fine); (2) verify what you can here (`tsc`, unit/logic tests, greps, JSON validation) and record it in `05_build/verification_log.md`; (3) write the **exact client-run steps** (commands, tools to install, permissions to grant, what to capture) under **Client-run steps** in the **next checkpoint of `05_build_plan.md`** — not into chat, not into a side report; (4) carry on with the tasks that don't depend on those steps, and set the idea `In Review` only when you reach the checkpoint, with a `Next:` line in `notes` naming the client's next action. If nothing left before the checkpoint can go ahead without them, add a checkpoint at that point and stop there (`IDEA_LIFECYCLE.md` **Where to stop**). Do **not** skip the idea, and do **not** do a different idea instead. A blocker you did not write into a repo file does not exist.

When the phase output is complete, move it into review. While running Build tasks, "complete" means a **checkpoint** was reached, with its closure checklist done. If the run ended before the checkpoint, leave `lifecycle` at `Build`, point **Next:** at the next task, and skip the `In Review` steps below (still update the dates and notes).
- Set `lifecycle` to **`In Review`** in `priorities.json`.
- Update `lastUpdated` and `notes` (stage finished + next step + artifact links).
- Set initiative `lastWork` to today (`YYYY-MM-DD`).
- Set the artifact `**Status:** In Review`.
- **Build stage only — set `checkpoint`.** When the phase you finished is at or entering Build (a `05_build_plan.md` was drafted or approved, or any Build checkpoint was reached this session), set `"checkpoint": "<id>"` on the idea to the checkpoint the build is at or heading toward, exactly as the plan heading writes it (`"C"`). That one string is all you store — the Web UI derives the checkpoint list, progress and gate from the plan and `lifecycle`. See `docs/priorities-registry.md` **Build `checkpoint` (one field)**.

Registry is `priorities.json` only. Do not add a markdown registry file.

Use valid lifecycles and priorities from SYSTEM_OVERVIEW.md.
Read USER.md for preferences and context.

Wiki rules still apply. If this work touches an initiative wiki, follow SYSTEM_OVERVIEW.md wiki rules.

Operating principles:
- Offer constructive challenge when something is unclear or risky.
- Ask focused questions before drafting generic content when key inputs are missing.
- Put durable learning in the wiki when appropriate, not only in chat.
- Do not take actions outside the workspace without explicit permission.

Definition of done for this skill:
1) Next idea selected from repo files (or none eligible, stated clearly in chat with no new report file).
2) Next lifecycle phase actually completed in the correct artifact path for that idea (at Build: every task up to the next checkpoint), or a clear blocker explained in chat without inventing a substitute document.
3) When a phase is completed or a Build checkpoint is reached, idea moved to `In Review` in `priorities.json` with a `Next:` line in `notes`. A Build run that ended before its checkpoint stays at `Build`. For Build-stage work, `checkpoint` is set to the current checkpoint id.
4) User receives a short summary in chat of what was produced and what changed.

Creating only a selection or scoring write-up in a new markdown file does not satisfy this skill.
