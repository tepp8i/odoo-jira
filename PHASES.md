# PHASES.md — project_gantt_view

This document guides a learner through each phase of the project using Claude Code / Claude CLI.
Read `CLAUDE.md` first. Use this file as a step-by-step companion during implementation.

---

## How to Use This Document

- Work through one phase at a time. Do not start the next phase until the current one is done.
- Use the suggested prompts as starting points. Adjust them based on what you find.
- Always re-read `CLAUDE.md` at the start of each new phase to stay aligned.
- Mark each checklist item as done before moving on.
- If Claude produces output that goes beyond the current phase scope, redirect it back.

---

## Phase 0 — Orientation & Setup

**Status:** Current phase.

### Learning Goals
- Understand how Odoo addons are structured
- Understand what OWL is and why it is used for Odoo 18 frontend
- Understand the difference between Odoo CE and Enterprise in the context of this project
- Understand why a custom view type is needed instead of reusing the Enterprise gantt

### Technical Goals
- Produce all Phase 0 planning documents: `CLAUDE.md`, `ROADMAP.md`, `PHASES.md`
- Confirm all known technical decisions before writing any code
- Identify remaining unknowns explicitly

### Expected Deliverables
- `CLAUDE.md` — complete, reviewed, all confirmed decisions recorded
- `ROADMAP.md` — phases defined, risks listed, backlog captured
- `PHASES.md` — this file

### Recommended Workflow
1. Read `CLAUDE.md` fully before asking Claude anything
2. Ask Claude to summarize the project scope and constraints
3. Ask Claude to analyze the repository structure
4. Ask Claude to describe the Phase 1 technical approach without writing code
5. Ask clarifying questions until there are no significant open questions remaining
6. Ask Claude to produce or update `ROADMAP.md` and `PHASES.md`

### Suggested Prompt Types
- "Read CLAUDE.md and summarize the project scope"
- "What is the minimal Odoo addon structure needed for Phase 1?"
- "What Odoo CE 18 components will be involved in this project?"
- "What are the open technical questions before Phase 1 can begin?"
- "Update CLAUDE.md with the following confirmed decisions: ..."

### Completion Checklist
- [ ] `CLAUDE.md` exists and reflects all confirmed decisions
- [ ] `ROADMAP.md` exists with phases, risks, and backlog
- [ ] `PHASES.md` exists (this file)
- [ ] All known open questions have been answered or documented
- [ ] No implementation has started

---

## Phase 1 — Minimal Working View

**Goal:** Build the smallest possible addon that Odoo CE 18 will load without errors,
registers a `custom_gantt` view type, and makes it visible in the Project task view switcher.
The view does not need to render correctly yet.

### Learning Goals
- Understand the structure of an Odoo addon (`__manifest__.py`, `__init__.py`, `models/`, `views/`, `static/`)
- Understand how Odoo loads Python models and XML views at startup
- Understand how OWL components are registered as Odoo view types using `viewRegistry`
- Understand how Odoo asset bundles work in `__manifest__.py`
- Understand how to extend an existing Odoo action via XML `inherit`

### Technical Goals
- Create a valid, installable Odoo addon skeleton
- Add `custom_planned_date_start` and `custom_planned_date_end` as `Date` fields on `project.task`
- Register `custom_gantt` as a view type in Odoo's frontend registry
- Add `custom_gantt` to the view switcher of the existing Project task action
- Load task data for the current project using `RelationalModel`

### Expected Deliverables
- `__manifest__.py`
- `__init__.py` (root and `models/`)
- `models/project_task.py` — two custom `Date` fields
- `security/ir.model.access.csv` — access rules for the new fields
- `views/project_task_views.xml` — view declaration + action inherit
- `static/src/js/custom_gantt_view.js` — viewRegistry registration
- `static/src/js/custom_gantt_model.js` — RelationalModel subclass, data loading
- `static/src/js/custom_gantt_renderer.js` — minimal OWL component (placeholder render)
- `static/src/xml/custom_gantt.xml` — minimal OWL template

### Recommended Workflow
1. Ask Claude to produce files one at a time, not all at once
2. Start with `__manifest__.py` and `__init__.py` — get the skeleton right first
3. Add the model extension next — install and verify the fields appear in Odoo
4. Add the view XML and action inherit — verify the view switcher button appears
5. Add the JS files last — verify the view loads without a JS console error
6. At each step, install the addon and check for errors before proceeding

### Suggested Prompt Types
- "Read CLAUDE.md and produce only `__manifest__.py` for Phase 1. Do not write other files."
- "Produce `models/project_task.py` that inherits project.task and adds the two confirmed Date fields."
- "Produce `views/project_task_views.xml` that declares a custom_gantt view and inherits the correct action. Use the action ID from CLAUDE.md."
- "Produce `custom_gantt_view.js` that registers the custom_gantt view type. Do not implement rendering yet."
- "The addon installs but I see this error: [paste error]. What is the likely cause?"

### Completion Checklist
- [ ] `odoo-bin -u project_gantt_view` completes with no Python errors
- [ ] `custom_planned_date_start` and `custom_planned_date_end` fields appear on `project.task` in Odoo
- [ ] The `custom_gantt` icon appears in the view switcher on the Project task list
- [ ] Clicking the view switcher button does not produce a Python traceback
- [ ] No JS console errors when the view is loaded
- [ ] Task records for the current project are accessible inside the OWL component

---

## Phase 2 — Timeline Rendering

**Goal:** Render task bars accurately on a day-level timeline. By the end of this phase,
the view should be visually functional: bars appear at the right position with the right width,
the header shows day columns, and both panels are in place.

### Learning Goals
- Understand how OWL components calculate layout using `onMounted` and `useRef`
- Understand how to translate date arithmetic into pixel positions
- Understand how horizontal scroll interacts with a fixed left panel
- Understand how OWL reactive state (`useState`) drives re-renders

### Technical Goals
- Implement two-panel layout: fixed task list panel (left), scrollable timeline panel (right)
- Render day-level column headers in the timeline panel
- Calculate number of visible columns from timeline panel width and day column width (60–80px)
- Anchor the initial visible range to today's date
- Calculate `barLeft` and `barWidth` from `custom_planned_date_start` and `custom_planned_date_end`
- Implement horizontal scroll so users can navigate left/right
- Tasks missing either date field are skipped silently (no crash, no bar rendered)

### Expected Deliverables
- Updated `custom_gantt_renderer.js` — two-panel layout, bar rendering, scroll
- Updated `custom_gantt.xml` — templates for both panels, header row, task rows, bars
- Updated `custom_gantt_model.js` — ensures `custom_planned_date_start`, `custom_planned_date_end`, `name`, `user_id` are loaded

### Recommended Workflow
1. Build and verify the two-panel layout structure first (no bars yet)
2. Add the timeline header with day columns
3. Add bar rendering for tasks with valid dates
4. Verify bar positions and widths are correct against known test data
5. Add horizontal scroll and verify navigation works
6. Verify tasks with missing dates are skipped without errors

### Suggested Prompt Types
- "Read CLAUDE.md. Implement the two-panel layout in `custom_gantt_renderer.js`. Do not add bar rendering yet."
- "Add a timeline header row that renders N day columns based on the container width and a day column width of 70px."
- "Implement bar rendering. Bar left position and width should be calculated from the confirmed formula in CLAUDE.md."
- "The bars appear but their positions are off by one day. Here is the current calculation: [paste code]. What is wrong?"
- "Implement horizontal scroll on the timeline panel. The task list panel should remain fixed."

### Completion Checklist
- [ ] Two-panel layout renders correctly
- [ ] Timeline header shows correct day labels
- [ ] Number of visible columns is calculated from actual container width
- [ ] Initial visible range starts from today's date
- [ ] Tasks with valid dates render as bars at correct positions
- [ ] Bar widths match the expected number of days
- [ ] Horizontal scroll works and navigates the timeline correctly
- [ ] Tasks with missing dates are skipped without any console error

---

## Phase 3 — UI Polish

**Goal:** Complete the confirmed UX behaviors and align the view visually with
`reference/timeline__tasks.jpeg`. After this phase, the view is considered feature-complete
for v1 MVP.

### Learning Goals
- Understand how CSS `position: sticky` works inside a scrollable container
- Understand how JS scroll event listeners interact with OWL reactive state
- Understand how to scope CSS to an addon without affecting the rest of Odoo

### Technical Goals
- Display warning icon for tasks missing `custom_planned_date_start` or `custom_planned_date_end`
- Implement sticky label: when a bar is clipped on the left, the task name slides to the left edge
  - CSS `position: sticky` handles the visual behavior
  - JS manages show/hide state of the label based on scroll offset vs. bar position
- Ensure bars clipped on either side are clipped visually, not hidden
- Display task `name` and `user_id` in the task list panel
- Align visual style with the reference image: row heights, column lines, fonts, colors

### Expected Deliverables
- Updated `custom_gantt_renderer.js` — sticky label logic, warning icon state
- Updated `custom_gantt.xml` — warning icon template, sticky label template, visual structure
- Scoped CSS (inline or in a `.css` file under `static/src/`) — layout, colors, row heights

### Recommended Workflow
1. Add the warning icon first — it is independent of scroll logic
2. Implement bar clipping (CSS only — `overflow: hidden` on container)
3. Implement the sticky label for left-clipped bars
4. Adjust visual styling to align with the reference image
5. Review against `reference/timeline__tasks.jpeg` and make targeted adjustments

### Suggested Prompt Types
- "Read CLAUDE.md. Add a warning icon to the task list panel for tasks missing either date field."
- "Implement bar clipping using CSS overflow. Bars should be clipped visually when they extend beyond the visible range."
- "Implement the sticky label behavior as described in CLAUDE.md confirmed decision #16."
- "Here is a screenshot of the current view and the reference image. What visual differences should I address first?"
- "Add scoped CSS for row heights, column separators, and font sizes. Do not affect Odoo's global styles."

### Completion Checklist
- [ ] Warning icon appears for every task missing either date field
- [ ] No warning icon appears for tasks with both date fields set
- [ ] Bars that extend beyond the visible range are clipped, not hidden
- [ ] Sticky label appears when a bar is clipped on the left
- [ ] Sticky label disappears when the bar's start date scrolls back into view
- [ ] Task name and user_id are visible in the task list panel
- [ ] Overall layout visually matches `reference/timeline__tasks.jpeg` at a practical level
- [ ] No read-only view implies editable interactions (no misleading hover states or cursors)
- [ ] Addon CSS does not affect unrelated Odoo views

---

## Phase 4 — Hardening & Stabilization

**Goal:** Make the addon reliable and clean enough for real use.
Fix edge cases, remove technical debt, and confirm the v1 is complete.

### Learning Goals
- Understand how to reason about edge cases in a data-driven UI
- Understand how to verify an Odoo addon installs and uninstalls cleanly
- Understand what "done" means for a minimal production-ready addon

### Technical Goals
- Handle all identified edge cases without crash or visual breakage
- Verify clean install and uninstall
- Clean up code: remove dead code, verify component separation matches `CLAUDE.md`
- Manual test pass against a real Odoo CE 18 instance with realistic data

### Edge Cases to Cover
- Project with no tasks at all
- Project where every task is missing one or both date fields
- Task where `custom_planned_date_start` equals `custom_planned_date_end` (single-day task)
- Task with a very long name (overflow in task list panel and on bar label)
- Task bar that starts far in the past or far in the future relative to today
- Very large number of tasks in a single project (visual performance, not lazy load)

### Expected Deliverables
- All edge cases handled in `custom_gantt_renderer.js` and `custom_gantt_model.js`
- Clean, reviewed codebase
- Verified install/uninstall behavior

### Recommended Workflow
1. List all known edge cases and test each one manually
2. Fix each issue in isolation — do not bundle multiple fixes
3. Review each file against the architecture in `CLAUDE.md`
4. Run a full install/uninstall cycle and verify no leftover data
5. Do a final pass against the reference image and the v1 completion criteria

### Suggested Prompt Types
- "Read CLAUDE.md. Here is the current renderer code: [paste]. Review it against the architecture principles and identify anything that should be cleaned up."
- "When the project has no tasks, the view shows [describe problem]. How should this be handled?"
- "A task with a very long name overflows the task list panel. How should I handle this with CSS only?"
- "Review the current `__manifest__.py` and confirm it is correct for Odoo CE 18."
- "Walk me through how to verify the addon uninstalls cleanly."

### Completion Checklist
- [ ] Project with no tasks renders an empty state without errors
- [ ] Project where all tasks have missing dates shows all tasks with warning icons, no crash
- [ ] Single-day task (start equals end) renders as a visible bar (minimum 1 column wide)
- [ ] Very long task names are truncated or handled cleanly in both panels
- [ ] No JS console errors under any of the edge cases
- [ ] `odoo-bin -u project_gantt_view` installs cleanly
- [ ] Uninstalling the addon removes the custom fields and view without leaving broken records
- [ ] Code structure matches the architecture described in `CLAUDE.md`
- [ ] v1 is considered complete

---

## Future Phases (Post-v1, Not Current Requirements)

The following are listed for orientation only. They are not confirmed requirements
and should not be started without an explicit re-scoping decision.

### Possible Phase 5 — Rescoped Interactions
If the project is re-scoped to include basic interactions:
- Click task bar to open the task form view
- Keyboard navigation through task rows

### Possible Phase 6 — Multi-Scale Timeline
If the project is re-scoped to support additional time scales:
- Week view and month view
- Scale toggle in the timeline header

### Possible Phase 7 — Advanced PM Features
If the project is re-scoped to support richer PM functionality:
- Drag to reschedule (change `custom_planned_date_start` / `custom_planned_date_end`)
- Task creation from gantt view
- Dependency lines between tasks
- Milestones
- Grouping by stage or assignee

### Possible Phase 8 — Hardening for Broader Use
If the project is re-scoped for wider deployment:
- RBAC / access control
- Multi-language support (i18n)
- Automated tests for bar calculation logic
- Extension to other models beyond `project.task`

---

## Quick Reference

| | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|---|---|---|---|---|---|
| Write code? | No | Yes | Yes | Yes | Yes |
| Create files? | No | Yes | No new files | Possibly CSS | No new files |
| Touch frontend? | No | Scaffold only | Full render | Polish | Cleanup |
| Touch backend? | No | Model + XML | No | No | No |
| Visual output? | None | View switcher button | Bars on timeline | Polished view | Same as Phase 3 |
