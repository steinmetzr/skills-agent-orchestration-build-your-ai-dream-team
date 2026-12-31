# Project Pulse Implementation Plan

## Summary

Build Mona's Project Pulse as a small static dashboard under `app/`, with project content sourced from JSON and a VS Code launch configuration that serves the app directory rather than a directory listing. The Orchestrator will use the Planner's order below, assign the Designer and Coder separate responsibilities, integrate the result, and validate it before handoff.

## Ordered implementation steps

1. **Prepare the dashboard contract**
   - Coder creates `app/project-data.json` first, using a top-level `projects` array.
   - Include every project field required by the brief: `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Include enough representative projects to demonstrate active work and multiple statuses, owners, and priority levels.
   - Keep values deterministic and human-readable.

2. **Build the semantic page structure**
   - Coder creates `app/index.html` after the data shape is agreed.
   - Use the exact page title **Project Pulse**.
   - Link `styles.css` and reference/load `project-data.json`.
   - Use an accessible dashboard landmark/heading, a project collection, and a card element for each project.
   - Render project name, owner, status, recent activity, and priority visibly.
   - Use the class name `project-card` for cards and explicit status/priority classes or hooks that CSS can style consistently.
   - Implement rendering in deterministic JavaScript using the JSON fetch data flow (or another explicit static loader) and include a concise visible error state if loading fails.

3. **Create the visual system**
   - Designer owns the design direction and implementation guidance for `app/styles.css`, with Coder making the final CSS edit unless the Orchestrator explicitly assigns the Designer direct edit access.
   - Include a `.dashboard` layout and a `.project-card` card treatment.
   - Establish clear typography, readable spacing, card shadows, rounded corners, status badges, and distinct priority/risk affordances.
   - Use a responsive grid that collapses cleanly from desktop to tablet/mobile widths.
   - Preserve accessible contrast, visible keyboard focus, semantic headings, and badge text that does not rely on color alone.

4. **Add runnable preview support**
   - Coder creates `.vscode/launch.json` as strict JSON with no comments.
   - Name the configuration exactly **Run Project Pulse Dashboard**.
   - Set `cwd` to `${workspaceFolder}/app`.
   - Use `python3 -m http.server 5500`.
   - Add `serverReadyAction` that opens `http://localhost:%s/index.html` so the browser reaches the dashboard rather than a directory listing.

5. **Integrate and validate**
   - The Orchestrator verifies references and data contract across all four files.
   - Designer reviews information hierarchy and responsive/accessibility behavior.
   - Coder runs syntax, JSON, and browser-facing checks.
   - Stop preview servers after validation and prepare the final handoff.

## File ownership and assignments

- `app/project-data.json`: Coder owns the schema and sample project records.
- `app/index.html`: Coder owns markup and data rendering; Designer specifies information hierarchy and accessibility.
- `app/styles.css`: Designer owns the visual design and responsive/accessibility decisions; Coder owns the CSS implementation if delegated under the Orchestrator.
- `.vscode/launch.json`: Coder owns this strict JSON configuration.
- `docs/project-pulse-plan.md`: Planner owns this plan; no implementation work belongs in this file.

## Dependencies and sequencing

The data contract and CSS need a clear page structure:

1. `app/project-data.json` must define field names before `app/index.html` uses them.
2. `app/index.html` must establish DOM hooks before `app/styles.css` can reliably target the dashboard and cards.
3. `app/styles.css` can begin only after the Designer and Coder agree on selector names, especially `.dashboard` and `.project-card`.
4. `.vscode/launch.json` depends on `app/` existing and `app/index.html` being the preview target, but it can be created in parallel with CSS once the app directory contract is known.
5. Integration validation depends on all app files and the launch configuration existing.

## Parallel-work decisions

**Parallel work:**

- Designer and Coder may work concurrently on design guidance versus static data, provided they do not edit the same file.
- Once the JSON field contract is approved, Coder may create `app/project-data.json` while Designer completes CSS direction or Coder begins `app/index.html`.
- Coder may create `.vscode/launch.json` in parallel with CSS implementation after `app/` and `index.html` exist or are committed to the agreed structure.
- The Designer should review Coder's HTML and CSS changes, but not directly overwrite Coder-owned implementation unless the Orchestrator changes file ownership.

**Sequential work:**

- Do not implement card rendering before the JSON schema is settled.
- Do not finalize responsive CSS before the semantic card markup and class names exist.
- Do not run launch or browser validation before all app files and `.vscode/launch.json` exist.
- Do not hand off before integration validation confirms the HTML, JSON, CSS, and launch target agree.

## Designer responsibilities

- Define the dashboard information hierarchy and first-view emphasis.
- Guide card layout, status badge treatment, priority/risk treatment, readable spacing, and contrast.
- Include polished affordances such as rounded corners, shadows, and clear typography.
- Specify a deterministic responsive layout and visible CSS hooks for `.dashboard` and `.project-card`.
- Review accessibility: semantic structure, keyboard visibility, text alternatives, and status/priority readability without color alone.
- Report the design decisions and validation risks to the Orchestrator.

## Coder responsibilities

- Implement `app/project-data.json`, `app/index.html`, and the final `app/styles.css` integration.
- Create `.vscode/launch.json` with strict JSON and the exact launch name, cwd, command, and index URL.
- Keep JavaScript simple and deterministic; handle failed or missing project data explicitly.
- Use file names and selectors exactly as specified by the repository acceptance checks.
- Validate the result, fix implementation errors, and report remaining risks.

## Edge cases and risks

- The JSON fetch must work from the HTTP preview, not from `file://` assumptions.
- Empty or malformed project data should not leave a blank or misleading dashboard.
- Missing fields could produce undefined text; rendering should protect or validate each required field.
- Long project names, owner names, activity text, or summaries require wrapping and fixed-layout fallbacks.
- Status and priority colors must have text labels and sufficient contrast.
- Small screens require one-column or compact card layout without horizontal page overflow.
- Port 5500 may already be occupied; validation should stop the existing server cleanly or report the conflict.
- Do not change unrelated repository files during implementation.

## Validation expectations

1. **File and JSON checks**
   - Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
   - Parse `app/project-data.json` and `.vscode/launch.json` with `python3 -m json.tool`.
   - Confirm `projects` is a top-level array and every project has `name`, `owner`, `status`, `recentActivity`, and `priority`.

2. **Markup and data checks**
   - Confirm `app/index.html` contains the exact title Project Pulse.
   - Confirm it references `styles.css` and `project-data.json`.
   - Confirm project cards use `project-card` and visibly show status, recentActivity, and priority values.

3. **Styling checks**
   - Confirm `app/styles.css` contains `.dashboard` and `.project-card`.
   - Confirm polished styling includes `border-radius` and `box-shadow`.
   - Review desktop, tablet, and mobile layouts and keyboard/contrast behavior.

4. **Launch checks**
   - Confirm `.vscode/launch.json` contains **Run Project Pulse Dashboard**.
   - Confirm `cwd` is `${workspaceFolder}/app`, the command is `python3 -m http.server 5500`, and `serverReadyAction` opens `http://localhost:%s/index.html`.
   - Run the launch configuration and confirm the browser shows Project Pulse rather than a server directory listing.
   - Stop the preview server after checking.

5. **Integration checks**
   - Reload the page after a clean browser cache and confirm cards render from JSON.
   - Confirm every project card has a name, owner, status, recent activity, and priority.
   - Use only the documented static app scope; do not introduce a framework or build step unless the Orchestrator updates this plan.

## Open questions

- The brief does not prescribe an exact project count or which sample names/owners Mona prefers; use a small, representative deterministic dataset.
- It does not prescribe a visual theme; the Designer should choose one that emphasizes clarity and contributor usefulness over decoration.
