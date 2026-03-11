# CLAUDE.md

## Project Identity
- Project name: project_gantt_view
- Project type: Odoo CE 18 addon
- Repository strategy: 1 repository contains 1 addon
- Primary integration target for v1: `project.task`
- Current phase: Phase 0 — Orientation & Setup

## Product Goal
- The goal of this project is to add a basic gantt chart timeline view to the default Odoo CE 18 Project Management module.
- The v1 MVP focuses on timeline visualization only.
- The first usable target is a read-only gantt/timeline view for `project.task`.
- This project is intended for users such as PM, BA, Dev, Manager, and Operators.

## Current Phase Focus
Phase 0 is for orientation, alignment, and project setup only.

In this phase, Claude should help with:
- clarifying project scope
- defining implementation phases
- preparing project guidance documents
- identifying likely extension points and risks
- proposing a practical implementation roadmap

In this phase, Claude must not jump into advanced implementation work unless explicitly asked later.

## Target Platform and Constraints
- Target platform: Odoo Community Edition 18
- The addon must be designed for Odoo CE, not Odoo Enterprise
- v1 must integrate only with `project.task`
- v1 will introduce 2 custom `Date` fields on `project.task`: `custom_planned_date_start` (start date) and `custom_planned_date_end` (deadline). The `custom_` prefix avoids naming conflicts with CE 18 core and community modules.
- v1 should prioritize an OWL-based frontend approach
- UI reference assets will be stored in a `reference/` folder inside the repository
- Confirmed UI reference for v1: `reference/timeline__tasks.jpeg`

## MVP Scope
### In Scope for MVP
- A gantt chart / timeline view for `project.task`
- Read-only visualization
- Timeline displayed at day level only, matching the reference image layout
- Custom fields `custom_planned_date_start` (start date) and `custom_planned_date_end` (deadline) on `project.task`
- Per-project gantt view: each project has its own gantt view
- Alignment with `reference/timeline__tasks.jpeg` as primary UI reference
- Responsive timeline: visible day range adapts to screen width; initial range starts from today's date; users scroll left/right to navigate
- Two-panel layout: task list panel on the left, timeline panel on the right
- Tasks missing `custom_planned_date_start` or `custom_planned_date_end` are hidden from the timeline and shown in the task list panel with a warning icon

### Out of Scope for MVP
- Creating tasks directly from the gantt view
- Drag and drop
- Task dependency handling
- Grouping
- Advanced interactions
- Milestones
- Automatic scheduling logic
- Multi-scale support beyond day view in v1
- Role-based access control (RBAC)

## Confirmed Decisions
The following open questions and risks have been explicitly resolved:

1. **Date fields:** `custom_planned_date_start` and `custom_planned_date_end` will be created as custom fields on `project.task`. The `custom_` prefix is added to avoid naming conflicts with existing CE 18 fields or community modules. Odoo CE 18 does not have a suitable out-of-the-box start date field for tasks.
2. **UI reference:** `reference/timeline__tasks.jpeg` is the confirmed design reference for v1.
3. **Timeline granularity:** Day-level only, consistent with the reference image.
4. **Gantt view scope:** Each project has its own gantt view (per-project, not cross-project).
5. **RBAC:** Not included in v1 MVP.
6. **Enterprise gantt internals:** Confirmed unavailable in Odoo CE. The gantt view must be built from scratch using OWL.
7. **View type name:** `custom_gantt` — avoids conflict with Odoo Enterprise's reserved `gantt` view type name.
8. **Timeline range:** Responsive. The number of visible days is calculated from the current screen width. The initial visible range starts from today's date. Users can scroll left/right to navigate to earlier or later tasks.
9. **Tasks with missing dates:** Tasks missing `planned_date_start` or `planned_date_end` are not rendered as bars on the timeline. They are shown in the task list panel with a warning icon to indicate incomplete date fields.
10. **Layout:** Two-panel layout is confirmed — task list panel on the left, timeline panel on the right, consistent with the reference image.
11. **Field type for date fields:** Both `planned_date_start` and `planned_date_end` use Odoo `Date` type (date only, no time component). This is sufficient for day-level timeline granularity.
12. **Field name conflict check:** The `custom_` prefix on both fields resolves the conflict risk. No further verification needed.
13. **viewRegistry API:** `viewRegistry.add` works the same in Odoo 17 and 18. Both use OWL's Registry system. No breaking change to account for.
14. **View registration approach:** Register `custom_gantt` as a new view type via JS, and extend the existing Project task action via XML `inherit` to add `custom_gantt` to its `view_mode` list. The action to inherit is `project.act_project_project_2_project_task_all`.
15. **Day column width:** 60px–80px per day column. Use this range as the basis for calculating the number of visible columns from screen width.
16. **Bar clipping behavior:** When a task bar extends beyond the visible range, clip it visually (do not hide). When the bar is clipped on the left (start date is off-screen), use CSS `position: sticky` for the visual label behavior, and JS to manage the show/hide state of the sticky label.
17. **Owner field:** Use `user_id` (Many2one) for displaying task owner in the task list panel.
18. **Model base class:** The gantt model will extend `RelationalModel` (Odoo 18 web framework).

## Architecture Principles
- Prefer simple, incremental implementation over broad or clever abstractions
- Keep the addon understandable for a learner using Claude Code / Claude CLI
- Favor maintainability and clarity over feature completeness in early phases
- Separate concerns clearly across manifest, models, views, assets, and frontend logic
- Avoid overengineering in v1
- Build the project in phases, with each phase having a narrow and explicit scope

## Odoo Module Rules
- Follow standard Odoo addon structure and conventions
- Prefer extension and integration patterns appropriate for Odoo addons
- Avoid unnecessary modification of unrelated Project module behavior
- Keep model changes minimal
- Reuse existing Odoo CE fields where possible, as agreed for v1
- Do not assume Enterprise-only components or behaviors are available
- Keep module organization clear across Python, XML, static assets, and any frontend logic

## Frontend / OWL Rules
- Prioritize an OWL-based frontend approach for the gantt/timeline view
- Keep frontend components small, focused, and easy to understand
- Avoid mixing too much rendering logic, data loading logic, and interaction logic in a single file
- Build the frontend in thin slices, not as a large all-in-one implementation
- Do not add interaction features that are explicitly out of scope for the current phase or MVP
- Preserve room for future enhancements without implementing them prematurely

## Data Model Rules
- Introduce exactly 2 custom `Date` fields on `project.task`: `custom_planned_date_start` and `custom_planned_date_end`. These are confirmed for v1.
- The `custom_` prefix is the confirmed strategy for avoiding naming conflicts.
- Do not add any other custom fields beyond these two confirmed fields in v1
- Do not add dependency, milestone, or scheduling data structures in v1
- Keep the data assumptions explicit and call out any uncertainty rather than inventing new structures

## UX / UI Rules
- The confirmed UI reference is `reference/timeline__tasks.jpeg` — use it as the primary design direction for the gantt/timeline UI
- Preserve the overall layout direction, visual hierarchy, and timeline presentation style where practical
- Timeline header shows day-level date units only, consistent with the reference image
- The number of visible days adapts to the current screen width (responsive)
- The initial visible range starts from today's date
- Two-panel layout: task list on the left, timeline on the right (consistent with reference image)
- Tasks missing either `custom_planned_date_start` or `custom_planned_date_end` are not shown as bars; they appear in the task list panel with a warning icon instead
- Day column width: 60px–80px per column; use this to calculate the number of visible day columns from screen width
- When a task bar extends beyond the visible range, clip it visually — do not hide it
- When a bar is clipped on the left, use CSS `position: sticky` for the label visual behavior; JS manages the show/hide state of the sticky label
- Task owner is displayed using `user_id` (Many2one field on `project.task`)
- Adapt only when required by Odoo CE constraints, technical feasibility, or confirmed scope decisions
- Keep the UI clean, readable, and oriented toward timeline visibility
- Since v1 is read-only, do not imply editable interactions in the interface
- Do not invent advanced controls that are not part of the confirmed MVP scope

## Scope Guardrails
- Phase 0 is documentation and planning only
- Do not implement advanced gantt features in Phase 0
- Do not add drag and drop
- Do not add task creation from gantt
- Do not add dependency lines or dependency logic
- Do not add grouping
- Do not add milestone support
- Do not add multiple timeline scales unless explicitly re-scoped later
- Do not expand beyond `project.task` in v1
- Do not assume availability of Enterprise gantt internals in Odoo CE

## Working Style for Claude
When working in this repository, Claude should:
- read the existing repository structure before proposing major changes
- follow this document as the primary project instruction
- propose plans before broad implementation work
- keep recommendations phase-based and incremental
- explain assumptions, risks, and trade-offs clearly
- identify unknowns explicitly instead of filling gaps with invented details
- keep changes tightly aligned with the current phase
- make outputs easy for a learner to follow and review

## What Claude Must Not Do
- Do not invent missing business or technical requirements
- Do not assume Enterprise-only gantt support exists in CE
- Do not redesign the project into a separate standalone app
- Do not expand the addon scope beyond the confirmed MVP
- Do not add interactions or PM logic that are out of scope
- Do not introduce unnecessary dependencies without clear justification
- Do not refactor unrelated parts of the codebase
- Do not treat future-phase ideas as current requirements

## Expected Deliverables for Phase 0
Phase 0 should produce orientation and planning artifacts only:
- `CLAUDE.md`
- `ROADMAP.md`
- `PHASES.md`

Optional analysis outputs may include:
- implementation notes
- architecture observations
- risk list
- open questions list

## Definition of Done for Phase 0
Phase 0 is considered complete when:
- the project scope is clearly documented
- the MVP boundaries are clearly documented
- the current phase boundaries are clear
- the project guidance documents are ready for use in Claude Code / Claude CLI
- roadmap and phase structure are defined
- known unknowns and risks are made explicit