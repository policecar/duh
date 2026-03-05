---
name: dew
description: dew workflow orchestrator. Manages the six-stage development process (Discover → Design → Demonstrate → Develop → Document → Debrief), tracking state, loading artifact context, invoking stage skills, and maintaining git history at stage boundaries.
---

# dew Workflow Orchestrator

**dew** is a structured engineering process for building software with rigor and measurability. Every stage is an interactive conversation — this orchestrator loads context and hands off to the appropriate stage skill, which runs directly in the current session.

| Stage | Plugin | Skill | Artifact |
|-------|--------|-------|----------|
| **Quick** | dew | `/dew quick` | `.dew/docs/quick-<slug>.md` |
| **Discover** | dew | `/dew-discover` | `.dew/docs/01-discover.md` |
| **Design** | dew | `/dew-design` | `.dew/docs/02-design.md` |
| **Demonstrate** | dew | `/dew-demonstrate` | `.dew/design-verification/DESIGN_VERIFICATION.md` |
| **Develop** | dew | `/dew-develop` | production code in repo |
| **Document** | dew | `/dew-document` | `docs/` Hugo site |
| **Debrief** | dew | `/dew-debrief` | `.dew/docs/06-debrief.md` |

**Commands:**
- `/dew` — continue from the current active stage
- `/dew new` — start a new dew project
- `/dew quick` — fast-lane for small changes (compressed single-session cycle)
- `/dew done` — complete the current stage: write artifact, update state, commit, then prompt for `/clear`
- `/dew pause` — snapshot conversation context to `.dew/context.md`, commit, safe to quit
- `/dew resume` — restore context from `.dew/context.md` and re-enter the active stage
- `/dew status` — show current state without entering a stage
- `/dew back <stage>` — backtrack to an earlier stage
- `/dew-<stage-name>` — jump to a named stage (dew-discover / dew-design / dew-demonstrate / dew-develop / dew-document / dew-debrief)

**Command presentation**: When showing any command to the user, always use the short form without the `dew:` namespace prefix (e.g., `/dew done`, NEVER(!) `/dew:dew done`). The namespace prefix is an internal Claude Code routing detail and must not be shown to users.

---

## Current Save State

!`cat .dew/state.md 2>/dev/null || echo "DEW_STATUS: none — no active project found"`

## Current Repository Status

!`git status --short 2>/dev/null || echo "(not a git repository — commits will be skipped)"`

---

## Instructions

Arguments provided: `$ARGUMENTS`

### Step 1 — Determine Action

| Condition | Action |
|-----------|--------|
| State is "none" **or** ARGUMENTS contains `new` | → **Initialize** a new project (Step 2) |
| ARGUMENTS starts with `quick` | → **Quick lane**: invoke `Skill("dew:dew-quick")` with any remaining arguments passed through. This is a self-contained cycle — it does not use state.md or interact with the stage machinery. |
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
   - Check whether `.dew/docs/` or `.dew/design-verification/` contain any files.
   - If they do, read `.dew/state.md` to get the previous project name.
   - **Determine the next archive number**: List directories in `.dew/archive/`, find the highest `NNN` prefix (from `NNN-*` pattern), and increment by 1. If no archive exists yet, start at `001`. Zero-pad to three digits.
   - Run `mkdir -p .dew/archive/<NNN>-<previous-project-name>`.
   - Move the artifacts into the archive:
     - `mv .dew/docs .dew/archive/<NNN>-<previous-project-name>/docs`
     - `mv .dew/design-verification .dew/archive/<NNN>-<previous-project-name>/design-verification` (if it exists)
     - `mv .dew/state.md .dew/archive/<NNN>-<previous-project-name>/state.md`
   - If in a git repo, commit: `dew(archive): archive <NNN>-<previous-project-name>`

2. Ask the user:
   - "What are we building? Give it a short slug-friendly name (e.g., `retina-pipeline`, `auth-system`)."
   - "Is this a **new project**, a **major new feature** in an existing codebase, or a **revisit/fix** of something in progress?"

3. Run `mkdir -p .dew/docs` to create the artifact directory.

4. Write `.dew/state.md` using the State File Format at the bottom of this file.

5. If in a git repo, commit the state file:
   - Message: `dew(init): begin dew for <project-name>`

6. Set active stage to `discover` and enter the stage (Step 3).

---

### Step 3 — Enter Stage

Read the `Active Stage` from the save state. Load context for the stage (read any prerequisite artifacts). Then invoke the appropriate stage skill using the Skill tool.

**Context loading per stage:**

- **discover**: No prior artifacts. If revisit, read `.dew/docs/01-discover.md` and summarize what changed.
- **design**: Read `.dew/docs/01-discover.md` and present its contents to establish context before invoking the skill.
- **demonstrate**: Read `.dew/docs/02-design.md` and present its contents before invoking the skill.
- **develop**: Read `.dew/docs/02-design.md` and `.dew/design-verification/DESIGN_VERIFICATION.md`. Then perform a **scope coverage check**: read the Must-Have and Nice-to-Have lists from `.dew/docs/01-discover.md`, compare them against the IDD's implementation steps, and if any items lack coverage, present the gaps to the user before invoking the skill. Do not load the full Discover document into context.
- **document**: Read `.dew/docs/01-discover.md`, `.dew/docs/02-design.md`, and `.dew/design-verification/DESIGN_VERIFICATION.md` and present all three before invoking the skill.
- **debrief**: Read `.dew/state.md` (full contents including backtrack log) and present it before invoking the skill.

**After loading context**, briefly tell the user:
- Which stage we are entering
- What context was loaded
- That you are now invoking the stage skill

Then invoke the stage skill via the Skill tool:
- discover → `Skill("dew:dew-discover")`
- design → `Skill("dew:dew-design")`
- demonstrate → `Skill("dew:dew-demonstrate")`
- develop → `Skill("dew:dew-develop")`
- document → `Skill("dew:dew-document")`
- debrief → `Skill("dew:dew-debrief")`

**If this is a revisit** (backtrack log is non-empty for this stage), prepend a brief summary of why we are back here before invoking the skill, so the stage skill has the backtrack context.

---

### Step 4 — Complete Stage (triggered by `/dew done`)

When the user invokes `/dew done`:

1. **Write the stage artifact** by synthesizing the conversation:
   - discover → write `.dew/docs/01-discover.md`
   - design → write `.dew/docs/02-design.md`
   - demonstrate → finalize `.dew/design-verification/DESIGN_VERIFICATION.md` (test programs were written during the stage)
   - develop → no additional artifact; code is already in the repo
   - document → finalize the Hugo site files
   - debrief → write `.dew/docs/06-debrief.md`

2. **Update `.dew/state.md`**:
   - Mark the completed stage with today's date
   - Advance `Active Stage` to the next stage (or `complete` if debrief is done)
   - Mark the artifact as complete in the Artifacts table

3. **Git commit** (if in a git repo):
   - Stage `.dew/state.md` and any new/changed files in `.dew/docs/` or `.dew/design-verification/`
   - Message: `dew(<stage>): complete <stage-name> for <project-name>`
   - Example: `dew(discover): complete discovery for retina-pipeline`
   - Do **not** push unless explicitly asked

4. **If the completed stage is debrief** (cycle is now complete), archive the cycle:
   - Read `.dew/state.md` to get the project name.
   - **Determine the next archive number**: List directories in `.dew/archive/`, find the highest `NNN` prefix (from `NNN-*` pattern), and increment by 1. If no archive exists yet, start at `001`. Zero-pad to three digits.
   - Run `mkdir -p .dew/archive/<NNN>-<project-name>`.
   - Move the artifacts into the archive:
     - `mv .dew/docs .dew/archive/<NNN>-<project-name>/docs`
     - `mv .dew/design-verification .dew/archive/<NNN>-<project-name>/design-verification` (if it exists)
     - `mv .dew/state.md .dew/archive/<NNN>-<project-name>/state.md`
   - Commit: `dew(archive): archive <NNN>-<project-name>`
   - Tell the user: **"Cycle archived to `.dew/archive/<NNN>-<project-name>/`. Run `/dew new` to start a new cycle."**
   - Stop — do not prompt for `/clear` or next stage.

5. **Show a summary** and prompt for context reset (all stages except debrief):
   - What artifact was written
   - What stage is next and what it will focus on
   - Flag anything from the conversation that might warrant backtracking before proceeding
   - Then say: **"Run `/clear` and then `/dew` to begin the next stage with a clean context."**

---

### Backtrack Protocol

When the user invokes `/dew back <stage>`:

1. Ask for the reason if not provided: "What did you find that requires going back to [stage]?"

2. Update `.dew/state.md`:
   - Add an entry to the Backtrack Log
   - Set `Active Stage` to the target stage
   - Mark all intermediate stages as `needs-revisit`

3. Commit the state update:
   - Message: `dew(backtrack): return to <stage> — <brief reason>`

4. Enter the stage (Step 3) with the backtrack context loaded.

---

### Pause Protocol

When the user invokes `/dew pause`:

1. **Synthesize the conversation** into `.dew/context.md` with the following structure:

```markdown
# dew Context Snapshot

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
   - Stage `.dew/context.md`
   - Message: `dew(pause): <stage> for <project-name>`

3. **Tell the user**: "Context saved to `.dew/context.md`. It's safe to quit. Run `/dew resume` in a new session to pick up where we left off."

---

### Resume Protocol

When the user invokes `/dew resume`:

1. **Check for `.dew/context.md`**. If it does not exist, tell the user: "No paused context found. Run `/dew` to enter the current stage fresh." Then stop.

2. **Read `.dew/context.md`** and present its contents to the user as a recap: "Here's where we left off:" followed by the snapshot.

3. **Load the normal stage context** (same as Step 3 — read prerequisite artifacts for the active stage).

4. **Invoke the stage skill**, prepending the context snapshot so the skill has full awareness of prior progress.

5. **Delete `.dew/context.md`** after the stage skill is successfully invoked (the context is now live in the conversation). Do **not** commit the deletion — it will be cleaned up by the next `/dew done` or `/dew pause` commit.

---

### Status Report

When `/dew status` is invoked:

```
dew: <project-name> (<type>)
─────────────────────────────────────────
  [✓] Discover      completed <date>
  [✓] Design        completed <date>
  [→] Demonstrate   in progress
  [ ] Develop       pending
  [ ] Document      pending
  [ ] Debrief       pending

Backtracks:  0
Artifacts:
  .dew/docs/01-discover.md               ✓
  .dew/docs/02-design.md                 ✓
  .dew/design-verification/DESIGN_VERIFICATION.md   in progress

Archived cycles:
  .dew/archive/001-retina-pipeline/
  .dew/archive/002-auth-system/
```

If `.dew/archive/` exists, list its subdirectories under "Archived cycles". If no archive exists, omit that section.

Then stop — do not invoke any stage skill.

---

## Open Questions

- Audit/review tasks (e.g., "review all existing X against current docs") have no natural home in the construction-oriented stage flow. They don't produce a "design" artifact, don't have testable "assumptions" for Demonstrate, and compete with concrete implementation steps in Develop. How should mixed-type scope (construction + audit) be handled — split into separate mini-cycles, or adapt stages to accommodate both?

---

## State File Format

`.dew/state.md`:

```markdown
# dew Save State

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
| Discover | .dew/docs/01-discover.md | pending |
| Design (IDD) | .dew/docs/02-design.md | pending |
| Demonstrate | .dew/design-verification/DESIGN_VERIFICATION.md | pending |
| Develop | (codebase) | pending |
| Document | docs/ | pending |
| Debrief | .dew/docs/06-debrief.md | pending |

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
