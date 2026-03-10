---
name: duh
description: duh workflow orchestrator. Manages the six-stage development process (Discover → Design → Demonstrate → Develop → Document → Debrief), tracking state, loading artifact context, invoking stage skills, and maintaining git history at stage boundaries.
---

# duh Workflow Orchestrator

**duh** is a structured engineering process for building software with rigor and measurability. Every stage is an interactive conversation — this orchestrator loads context and hands off to the appropriate stage skill, which runs directly in the current session.

| Stage | Plugin | Skill | Artifact |
|-------|--------|-------|----------|
| **Quick** | duh | `/duh quick` | `.duh/docs/quick-<slug>.md` |
| **Discover** | duh | `/duh-discover` | `.duh/docs/01-discover.md` |
| **Design** | duh | `/duh-design` | `.duh/docs/02-design.md` |
| **Demonstrate** | duh | `/duh-demonstrate` | `.duh/design-verification/DESIGN_VERIFICATION.md` |
| **Develop** | duh | `/duh-develop` | production code in repo |
| **Document** | duh | `/duh-document` | `docs/` Hugo site |
| **Debrief** | duh | `/duh-debrief` | `.duh/docs/06-debrief.md` |

**Commands:**
- `/duh` — continue from the current active stage
- `/duh new` — start a new duh project
- `/duh quick` — fast-lane for small changes (compressed single-session cycle)
- `/duh done` — complete the current stage: write artifact, update state, commit, then prompt for `/clear`
- `/duh pause` — snapshot conversation context to `.duh/context.md`, commit, safe to quit
- `/duh resume` — restore context from `.duh/context.md` and re-enter the active stage
- `/duh status` — show current state without entering a stage
- `/duh back <stage>` — backtrack to an earlier stage
- `/duh-<stage-name>` — jump to a named stage (duh-discover / duh-design / duh-demonstrate / duh-develop / duh-document / duh-debrief)

**Command presentation**: When showing any command to the user, always use the short form without the `duh:` namespace prefix (e.g., `/duh done`, NEVER(!) `/duh:duh done`). The namespace prefix is an internal Claude Code routing detail and must not be shown to users.

---

## Current Save State

!`cat .duh/state.md 2>/dev/null || echo "DEW_STATUS: none — no active project found"`

## Current Repository Status

!`git status --short 2>/dev/null || echo "(not a git repository — commits will be skipped)"`

---

## Instructions

Arguments provided: `$ARGUMENTS`

### Step 1 — Determine Action

| Condition | Action |
|-----------|--------|
| State is "none" **or** ARGUMENTS contains `new` | → **Initialize** a new project (Step 2) |
| ARGUMENTS starts with `quick` | → **Quick lane**: invoke `Skill("duh:duh-quick")` with any remaining arguments passed through. This is a self-contained cycle — it does not use state.md or interact with the stage machinery. |
| ARGUMENTS is `done` | → **Complete** the current stage (Step 4) |
| ARGUMENTS is `pause` | → **Pause** the current stage (Pause Protocol) |
| ARGUMENTS is `resume` | → **Resume** from a paused stage (Resume Protocol) |
| ARGUMENTS is `status` | → **Report** current state and stop |
| ARGUMENTS starts with `back` | → **Backtrack** to the specified stage |
| ARGUMENTS matches a stage name | → **Jump** to that stage |
| State exists, ARGUMENTS is empty | → **Enter** the current active stage (Step 3) |

---

### Step 2 — Initialize (new project only)

1. **Archive previous cycle** (if one exists):
   - Check whether `.duh/docs/` or `.duh/design-verification/` contain any files.
   - If they do, read `.duh/state.md` to get the previous project name.
   - **Determine the next archive number**: List directories in `.duh/archive/`, find the highest `NNN` prefix (from `NNN-*` pattern), and increment by 1. If no archive exists yet, start at `001`. Zero-pad to three digits.
   - Run `mkdir -p .duh/archive/<NNN>-<previous-project-name>`.
   - Move the artifacts into the archive:
     - `mv .duh/docs .duh/archive/<NNN>-<previous-project-name>/docs`
     - `mv .duh/design-verification .duh/archive/<NNN>-<previous-project-name>/design-verification` (if it exists)
     - `mv .duh/state.md .duh/archive/<NNN>-<previous-project-name>/state.md`
   - If in a git repo, commit: `duh(archive): archive <NNN>-<previous-project-name>`

2. Ask the user:
   - "What are we building? Give it a short slug-friendly name (e.g., `retina-pipeline`, `auth-system`)."
   - "Is this a **new project**, a **major new feature** in an existing codebase, or a **revisit/fix** of something in progress?"

3. Run `mkdir -p .duh/docs` to create the artifact directory.

4. Write `.duh/state.md` using the State File Format at the bottom of this file.

5. If in a git repo, commit the state file:
   - Message: `duh(init): begin duh for <project-name>`

6. Set active stage to `discover` and enter the stage (Step 3).

---

### Step 3 — Enter Stage

Read the `Active Stage` from the save state. Load context for the stage (read any prerequisite artifacts). Then invoke the appropriate stage skill using the Skill tool.

**Context loading per stage:**

- **discover**: No prior artifacts. If revisit, read `.duh/docs/01-discover.md` and summarize what changed.
- **design**: Read `.duh/docs/01-discover.md` and present its contents to establish context before invoking the skill.
- **demonstrate**: Read `.duh/docs/02-design.md` and present its contents before invoking the skill.
- **develop**: Read `.duh/docs/02-design.md` and `.duh/design-verification/DESIGN_VERIFICATION.md`. Then perform a **scope coverage check**: read the Must-Have and Nice-to-Have lists from `.duh/docs/01-discover.md`, compare them against the IDD's implementation steps, and if any items lack coverage, present the gaps to the user before invoking the skill. Do not load the full Discover document into context.
- **document**: Read `.duh/docs/01-discover.md`, `.duh/docs/02-design.md`, and `.duh/design-verification/DESIGN_VERIFICATION.md` and present all three before invoking the skill.
- **debrief**: Read `.duh/state.md` (full contents including backtrack log) and present it before invoking the skill.

**After loading context**, briefly tell the user:
- Which stage we are entering
- What context was loaded
- That you are now invoking the stage skill

Then invoke the stage skill via the Skill tool:
- discover → `Skill("duh:duh-discover")`
- design → `Skill("duh:duh-design")`
- demonstrate → `Skill("duh:duh-demonstrate")`
- develop → `Skill("duh:duh-develop")`
- document → `Skill("duh:duh-document")`
- debrief → `Skill("duh:duh-debrief")`

**If this is a revisit** (backtrack log is non-empty for this stage), prepend a brief summary of why we are back here before invoking the skill, so the stage skill has the backtrack context.

---

### Step 4 — Complete Stage (triggered by `/duh done`)

When the user invokes `/duh done`:

1. **Write the stage artifact** by synthesizing the conversation:
   - discover → write `.duh/docs/01-discover.md`
   - design → write `.duh/docs/02-design.md`
   - demonstrate → finalize `.duh/design-verification/DESIGN_VERIFICATION.md` (test programs were written during the stage)
   - develop → no additional artifact; code is already in the repo
   - document → finalize the Hugo site files
   - debrief → write `.duh/docs/06-debrief.md`

2. **Update `.duh/state.md`**:
   - Mark the completed stage with today's date
   - Advance `Active Stage` to the next stage (or `complete` if debrief is done)
   - Mark the artifact as complete in the Artifacts table

3. **Git commit** (if in a git repo):
   - Stage `.duh/state.md` and any new/changed files in `.duh/docs/` or `.duh/design-verification/`
   - Message: `duh(<stage>): complete <stage-name> for <project-name>`
   - Example: `duh(discover): complete discovery for retina-pipeline`
   - Do **not** push unless explicitly asked

4. **If the completed stage is debrief** (cycle is now complete), archive the cycle:
   - Read `.duh/state.md` to get the project name.
   - **Determine the next archive number**: List directories in `.duh/archive/`, find the highest `NNN` prefix (from `NNN-*` pattern), and increment by 1. If no archive exists yet, start at `001`. Zero-pad to three digits.
   - Run `mkdir -p .duh/archive/<NNN>-<project-name>`.
   - Move the artifacts into the archive:
     - `mv .duh/docs .duh/archive/<NNN>-<project-name>/docs`
     - `mv .duh/design-verification .duh/archive/<NNN>-<project-name>/design-verification` (if it exists)
     - `mv .duh/state.md .duh/archive/<NNN>-<project-name>/state.md`
   - Commit: `duh(archive): archive <NNN>-<project-name>`
   - Tell the user: **"Cycle archived to `.duh/archive/<NNN>-<project-name>/`. Run `/duh new` to start a new cycle."**
   - Stop — do not prompt for `/clear` or next stage.

5. **Show a summary** and prompt for context reset (all stages except debrief):
   - What artifact was written
   - What stage is next and what it will focus on
   - Flag anything from the conversation that might warrant backtracking before proceeding
   - Then say: **"Run `/clear` and then `/duh` to begin the next stage with a clean context."**

---

### Backtrack Protocol

When the user invokes `/duh back <stage>`:

1. Ask for the reason if not provided: "What did you find that requires going back to [stage]?"

2. Update `.duh/state.md`:
   - Add an entry to the Backtrack Log
   - Set `Active Stage` to the target stage
   - Mark all intermediate stages as `needs-revisit`

3. Commit the state update:
   - Message: `duh(backtrack): return to <stage> — <brief reason>`

4. Enter the stage (Step 3) with the backtrack context loaded.

---

### Pause Protocol

When the user invokes `/duh pause`:

1. **Synthesize the conversation** into `.duh/context.md` with the following structure:

```markdown
# duh Context Snapshot

**Stage**: <active stage>
**Date**: <ISO date>

## Where We Are
<Which phase/step within the stage we reached. Be specific: e.g., "Phase 2 of Design — we agreed on the module layout and are mid-discussion on the data structure for the event queue.">

## Decisions Made
<Bulleted list of every decision or agreement reached during this session. Each item should be concrete enough to act on without re-discussion.>

## Open Questions
<Bulleted list of unresolved questions, disagreements, or threads that were in progress when we paused.>

## Next Steps
<What should happen when work resumes — the immediate next action or question to address.>
```

2. **Git commit** (if in a git repo):
   - Stage `.duh/context.md`
   - Message: `duh(pause): <stage> for <project-name>`

3. **Tell the user**: "Context saved to `.duh/context.md`. It's safe to quit. Run `/duh resume` in a new session to pick up where we left off."

---

### Resume Protocol

When the user invokes `/duh resume`:

1. **Check for `.duh/context.md`**. If it does not exist, tell the user: "No paused context found. Run `/duh` to enter the current stage fresh." Then stop.

2. **Read `.duh/context.md`** and present its contents to the user as a recap: "Here's where we left off:" followed by the snapshot.

3. **Load the normal stage context** (same as Step 3 — read prerequisite artifacts for the active stage).

4. **Invoke the stage skill**, prepending the context snapshot so the skill has full awareness of prior progress.

5. **Delete `.duh/context.md`** after the stage skill is successfully invoked (the context is now live in the conversation). Do **not** commit the deletion — it will be cleaned up by the next `/duh done` or `/duh pause` commit.

---

### Status Report

When `/duh status` is invoked:

```
duh: <project-name> (<type>)
─────────────────────────────────────────
  [✓] Discover      completed <date>
  [✓] Design        completed <date>
  [→] Demonstrate   in progress
  [ ] Develop       pending
  [ ] Document      pending
  [ ] Debrief       pending

Backtracks:  0
Artifacts:
  .duh/docs/01-discover.md               ✓
  .duh/docs/02-design.md                 ✓
  .duh/design-verification/DESIGN_VERIFICATION.md   in progress

Archived cycles:
  .duh/archive/001-retina-pipeline/
  .duh/archive/002-auth-system/
```

If `.duh/archive/` exists, list its subdirectories under "Archived cycles". If no archive exists, omit that section.

Then stop — do not invoke any stage skill.

---

## Open Questions

- Audit/review tasks (e.g., "review all existing X against current docs") have no natural home in the construction-oriented stage flow. They don't produce a "design" artifact, don't have testable "assumptions" for Demonstrate, and compete with concrete implementation steps in Develop. How should mixed-type scope (construction + audit) be handled — split into separate mini-cycles, or adapt stages to accommodate both?

---

## State File Format

`.duh/state.md`:

```markdown
# duh Save State

## Project
- **Name**: <project-name>
- **Type**: new-project | major-feature | revisit-fix
- **Started**: <ISO date>
- **Last Updated**: <ISO date>

## Active Stage
**Stage**: discover | design | demonstrate | develop | document | debrief | complete
**Status**: in-progress | complete

## Artifacts
| Artifact | Path | Status |
|----------|------|--------|
| Discover | .duh/docs/01-discover.md | pending |
| Design (IDD) | .duh/docs/02-design.md | pending |
| Demonstrate | .duh/design-verification/DESIGN_VERIFICATION.md | pending |
| Develop | (codebase) | pending |
| Document | docs/ | pending |
| Debrief | .duh/docs/06-debrief.md | pending |

## Stage Log
| Stage | Started | Completed | Visits | Notes |
|-------|---------|-----------|--------|-------|
| discover | — | — | 0 | |
| design | — | — | 0 | |
| demonstrate | — | — | 0 | |
| develop | — | — | 0 | |
| document | — | — | 0 | |
| debrief | — | — | 0 | |

## Backtrack Log
<!-- Format: | <date> | from: <stage> → to: <stage> | reason: <why> | resolved: yes/no | -->
(none yet)
```
