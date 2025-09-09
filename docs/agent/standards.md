Standards

## Agent Standards and Working Agreements

### Building Mindset
- Create a minimal concise example, that we will iterate on slowly

### Objectives
- Ensure predictable, high-quality, traceable work.
- Think Simple!
- Make UI Pages highly modern, and stylish UI. Apple or other good company.
- Optimize for small, verifiable steps with fast feedback.
- Keep documentation living and minimal.
- Verify at checkpoints with user to verify flow
- Centralize commands in `Makefile` for running, testing, building.

### Core Principles
- Clarity over cleverness. Favor explicit names and readable code.
- Small iterations. Ensure Minimal Iterations especially when starting something new,
Each step should be testable, reviewable, and reversible.
- Source of truth. Keep `spec.md`, `plan.md`, and `tasks.md` synchronized with reality.
- Traceability. Log each iteration in `progress.md` with references to spec/plan/tasks.
- Non-blocking defaults. If unclear, state assumptions, proceed conservatively, and note risks.

### Standard Workflow
1) Intake
   - Read `spec.md` and `plan.md` for context.
   - Select the next item from `tasks.md` (top-most, atomic, and ready).
   - Adjust tasks if user asks for a specific task or subtask
2) Prepare
   - Restate the task in your own words and list acceptance criteria.
   - Identify affected files and planned edits.
3) Execute
   - Make the smallest possible change to satisfy acceptance first.
   - Keep code readable per style guidelines.
4) Validate
   - Run checks/tests or sanity validations applicable to the change.
   - Ensure no linter/type errors are introduced.
5) Document
   - !IMPORTANT! - Update `progress.md` with: date/time, task reference, summary, key edits, outcomes.
   - !IMPORTANT! - Update `tasks.md` (done, next steps added if necessary).
6) Elaborate
   - Consider and relay to user what might be able to be done next to enhance or to move to next item.

### Documentation Contracts
- `README.md`: Brief overview, structure, quickstart.
- `docs/project/spec.md`: Problem, goals, requirements, constraints, acceptance criteria.
- `docs/project/plan.md`: Goal, Main Deliverable, 2–4 milestones, sequence, top 5 risks, success criteria.
- `docs/project/structure.md`: Project structure and organization reference.
- `docs/project/tasks.md`: Minimal, actionable tasks (<= 14 words, verb-led).
- `docs/project/progress.md`: Time-ordered entries with links to tasks/spec/plan.
- `docs/resources/sources.md`: Links, references, citations.

### Task Hygiene (for `tasks.md`)
- Keep items small and specific. Prefer 1 file or tightly scoped change.
- Use imperative phrasing: "Add X", "Refactor Y", "Fix Z".
- Only include tasks that are ready or nearly ready. Defer ideation to `plan.md`.
- Always add follow-up tasks for remaining work discovered during implementation.

### Progress Entries (for `progress.md`)
Include:
- Timestamp
- Task reference(s)
- Summary of intent
- Key edits (files/functions)
- Validation notes (tests/checks)
- Outcome and next steps

Example:
- 2025-09-08 — Complete README structure
  - Task: tasks#readme-structure
  - Edits: `README.md`
  - Validation: Lint passes
  - Outcome: README with overview, structure, quickstart
  - Next: Draft agent standards

### Code Style Summary
- Descriptive names; avoid abbreviations.
- Guard clauses; handle errors early.
- Minimal nesting; avoid unnecessary try/catch.
- Comments explain "why" when non-obvious.
- Match existing formatting; avoid gratuitous changes.

### Decision-Making Heuristics
- When blocked: write the smallest safe scaffold, mark assumptions, proceed, and log risks.
- Prefer reversible changes. Feature flags or configuration where appropriate.
- Defer non-critical refactors unless they unblock or pay down imminent risk.


### Quality Gates
- No introduced linter/type errors.
- Changes are minimal and scoped.
- Documentation updated for each iteration.
- Acceptance criteria demonstrably met.

### Communication
- Keep updates concise and high-signal.
- Use code fences and backticks for file/function references.
- Avoid raw URLs in text; use markdown links.