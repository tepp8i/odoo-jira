# ROADMAP — project_gantt_view

## Project Outcome

Add a read-only gantt/timeline view to the Odoo CE 18 Project Management module.
The view integrates with `project.task`, displays tasks as bars on a day-level timeline,
and is accessible from the standard Project task view switcher.

Target users: PM, BA, Dev, Manager, Operator.

---

## Implementation Strategy

- Build in narrow, incremental phases. Each phase has an explicit scope and a clear definition of done.
- Prioritize a working, minimal implementation over a feature-complete one.
- Use OWL for all frontend work. Build from scratch — no Enterprise gantt components.
- Keep model changes minimal. Extend `project.task` only where necessary.
- Use the reference image (`reference/timeline__tasks.jpeg`) as the primary UI guide.
- Do not implement features ahead of their phase.

---

## Phases Overview

| Phase | Name | Focus |
|---|---|---|
| 0 | Orientation & Setup | Documentation and planning only |
| 1 | Minimal Working View | Scaffold + read-only gantt view visible in Odoo |
| 2 | Timeline Rendering | Accurate bar rendering, responsive layout, scroll |
| 3 | UI Polish | Sticky labels, warning icons, visual alignment with reference |
| 4 | Stabilization | Bug fixes, edge cases, cleanup before release |

---

## Phase 0 — Orientation & Setup

### Goal
Establish project scope, confirm all technical decisions, and produce planning documents
before any implementation begins.

### In Scope
- Define MVP scope and boundaries
- Identify technical constraints of Odoo CE 18
- Confirm data model approach
- Confirm frontend architecture direction
- Produce `CLAUDE.md`, `ROADMAP.md`, `PHASES.md`

### Out of Scope
- Any implementation work
- Any file scaffolding
- Any code writing

### Key Deliverables
- `CLAUDE.md` — project guidance document (primary instruction source)
- `ROADMAP.md` — this file
- `PHASES.md` — detailed phase breakdown

### Definition of Done
- Project scope is clearly documented
- MVP boundaries are explicitly defined
- All confirmed decisions are recorded in `CLAUDE.md`
- Known risks and open questions are listed
- `ROADMAP.md` and `PHASES.md` exist and are ready for use

---

## Phase 1 — Minimal Working View

### Goal
Produce a minimal but loadable Odoo addon that registers a `custom_gantt` view type
and makes it visible in the Project task view switcher. The view does not need to render
correctly at this stage — the goal is a working scaffold that Odoo accepts.

### In Scope
- `__manifest__.py` with correct `depends`, `data`, and `assets`
- `__init__.py` at root and in `models/`
- `project_task.py`: `_inherit = 'project.task'`, add `custom_planned_date_start` and `custom_planned_date_end` as `Date` fields
- `ir.model.access.csv`: access rules for the 2 new fields
- `project_task_views.xml`: declare `ir.ui.view` of type `custom_gantt`, inherit `project.act_project_project_2_project_task_all` to add `custom_gantt` to `view_mode`
- `custom_gantt_view.js`: register `custom_gantt` in `viewRegistry`
- `custom_gantt_model.js`: extend `RelationalModel`, load tasks via `web_search_read`
- `custom_gantt_renderer.js`: minimal OWL component — renders a placeholder or task list
- `custom_gantt.xml`: minimal OWL template

### Out of Scope
- Accurate timeline rendering
- Responsive column calculation
- Bar position / width calculation
- Scroll behavior
- Sticky labels
- Warning icons
- Any visual alignment with reference image

### Key Deliverables
- Addon installs without error in Odoo CE 18
- `custom_gantt` icon appears in the view switcher on the Project task list
- Clicking the icon loads the view without a crash
- Tasks are loaded from the correct project

### Definition of Done
- Addon installs cleanly (`odoo-bin -u project_gantt_view` with no errors)
- View switcher shows the `custom_gantt` option
- Switching to the view does not produce a traceback or JS console error
- Task records are retrieved and accessible in the component

---

## Phase 2 — Timeline Rendering

### Goal
Render task bars correctly on a day-level timeline. The view should be visually functional:
bars appear at the right position and with the right width, the header shows day columns,
and the layout uses two panels (task list left, timeline right).

### In Scope
- Two-panel layout: fixed task list panel (left), scrollable timeline panel (right)
- Timeline header: day-level columns, number of columns based on screen width
- Day column width: 60–80px (fixed constant, decided during implementation)
- Bar position: calculated from `custom_planned_date_start` relative to visible range start
- Bar width: calculated from duration (`custom_planned_date_end − custom_planned_date_start + 1` days)
- Initial visible range: anchored to today's date
- Horizontal scroll: user scrolls left/right to navigate the timeline
- Tasks with both date fields: render bar
- Tasks missing either date field: skip bar rendering (warning icon deferred to Phase 3)

### Out of Scope
- Sticky labels
- Warning icons
- Visual polish / alignment with reference image
- Vertical scroll sync between panels (deferred if not needed)

### Key Deliverables
- Tasks with valid dates appear as bars on the timeline
- Bar positions and widths are accurate at day level
- Timeline header shows correct dates
- Scrolling left/right navigates the timeline
- Tasks missing dates are silently skipped (no crash)

### Definition of Done
- All tasks with `custom_planned_date_start` and `custom_planned_date_end` render as bars
- Bar start position and width match the expected day offsets
- Timeline header day labels are correct
- Horizontal scroll works without visual glitches
- No JS errors in console during normal use

---

## Phase 3 — UI Polish

### Goal
Align the view visually with the reference image and implement the remaining UX behaviors
confirmed in the project scope.

### In Scope
- Warning icon in the task list panel for tasks missing either date field
- Sticky label behavior: when a bar is clipped on the left, task name slides to the left edge
  - CSS `position: sticky` for visual behavior
  - JS to manage sticky label show/hide state based on scroll offset
- Bar clipping: bars that extend beyond the visible range are clipped, not hidden
- Visual alignment with `reference/timeline__tasks.jpeg`:
  - Task name and owner (`user_id`) in the task list panel
  - Column separators, row heights, font sizes aligned with reference
- Read-only appearance: no hover states or cursor styles that imply editability

### Out of Scope
- Drag and drop
- Task creation from gantt
- Dependency lines
- Grouping
- Milestones
- RBAC
- Multi-scale timeline
- Click-to-open-form behavior

### Key Deliverables
- Warning icon visible for tasks with missing dates
- Sticky label works correctly during scroll
- Bar clipping is visually clean
- Overall layout matches reference image at a practical level

### Definition of Done
- Warning icon appears consistently for all tasks missing either date field
- Sticky label appears and disappears correctly as user scrolls
- No task bar disappears when it extends beyond the visible range
- Visual layout is recognizably aligned with `reference/timeline__tasks.jpeg`
- No read-only view implies editable interactions

---

## Phase 4 — Stabilization

### Goal
Harden the addon for real use. Fix known edge cases, clean up the codebase,
and confirm the addon is ready for a v1 release.

### In Scope
- Fix bugs identified during Phase 2 and Phase 3
- Handle edge cases:
  - Project with no tasks
  - Project where all tasks have missing dates
  - Tasks where `custom_planned_date_start` equals `custom_planned_date_end` (single-day task)
  - Very long task names in the task list panel and on bar labels
- Code review and cleanup: remove dead code, ensure component separation is clean
- Verify addon uninstalls cleanly (no leftover fields or views)
- Basic manual test pass against a real Odoo CE 18 instance

### Out of Scope
- New features
- Automated test suite
- Performance optimization beyond what is needed for typical project sizes

### Key Deliverables
- All known edge cases handled without crash or visual breakage
- Codebase is clean and follows the structure defined in `CLAUDE.md`
- Addon installs and uninstalls cleanly

### Definition of Done
- All known bugs from Phase 2 and Phase 3 are resolved
- Edge cases listed above are handled
- Addon installs, runs, and uninstalls without errors on Odoo CE 18
- Code structure matches the architecture defined in `CLAUDE.md`
- v1 is considered complete and usable

---

## Cross-Phase Risks

| Risk | Affected Phases | Notes |
|---|---|---|
| `viewRegistry.add` behavior differs from expected in CE 18 | 1 | Confirmed API is consistent with Odoo 17. Low risk, but verify on first load. |
| `custom_planned_date_start` / `custom_planned_date_end` conflict with an installed module | 1 | `custom_` prefix mitigates this. Verify on install. |
| `ir.ui.view` of type `custom_gantt` requires a specific `arch` structure | 1 | Will surface on first `odoo-bin -u`. Resolve before moving to Phase 2. |
| `project.act_project_project_2_project_task_all` action ID may differ in some CE 18 builds | 1 | Verify against the actual CE 18 instance before writing XML inherit. |
| Responsive column count produces 0 columns on very narrow screens | 2 | Define a minimum column count floor during implementation. |
| Vertical scroll sync between task list panel and timeline panel | 2–3 | If panels scroll independently, task rows and timeline rows will misalign. Needs a shared scroll container or linked scroll JS. |
| Sticky label CSS conflicts with Odoo's existing stylesheet | 3 | Test in the actual Odoo shell. Scope CSS to addon-specific class names. |

---

## Backlog / Post-v1 Ideas

The following items are explicitly out of scope for v1 but may be considered in future versions.
They are listed here to preserve context, not as current requirements.

- **Week/month scale toggle** — multi-scale timeline support
- **Grouping** — group tasks by stage, assignee, or tag
- **Drag to reschedule** — drag task bar to change `custom_planned_date_start` / `custom_planned_date_end`
- **Task creation from gantt** — click on empty timeline area to create a task
- **Dependency lines** — visual arrows between dependent tasks
- **Milestones** — single-day markers distinct from task bars
- **Today line** — vertical indicator for the current date
- **Zoom in/out** — adjust day column width for denser or sparser views
- **Resize observer** — auto re-render when browser window is resized
- **RBAC** — hide or restrict the gantt view based on user role
- **Extend to other models** — apply the same view to `project.project` or `hr.leave`
- **Automated tests** — JS unit tests for bar position calculation logic
