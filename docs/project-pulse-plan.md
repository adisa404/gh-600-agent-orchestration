# Project Pulse Implementation Plan

## Summary

Build Mona's Project Pulse as a small, polished static dashboard in `app/`. The page must give contributors a fast view of project names, owners, status, recent activity, and priority. The implementation will use a top-level `projects` array in `app/project-data.json`, render it in `app/index.html`, style it in `app/styles.css`, and provide a deterministic VS Code preview in `.vscode/launch.json`.

This repository is an exercise template; no application implementation currently exists under `app/`. The implementation should therefore create the app files and launch configuration without changing the exercise instructions or agent definitions.

## Agent responsibilities

### Designer

The Designer owns the visual and accessibility specification and is responsible for:

- Defining the dashboard information hierarchy and responsive layout.
- Designing card structure, status badges, priority/risk treatment, readable spacing, and desktop/mobile states.
- Choosing a polished typography and color system with sufficient text contrast.
- Requiring visible focus states, semantic headings, and accessible status and priority labels.
- Producing the styling in `app/styles.css`, including deterministic `.dashboard` and `.project-card` selectors.
- Reviewing the rendered page for overflow, wrapping, and unusable states at narrow widths.

The Designer should not add application behavior or change launch configuration.

### Coder

The Coder owns implementation and integration across the assigned static app files:

- Create `app/project-data.json` with the top-level `projects` array and required fields.
- Implement semantic dashboard markup and project-card rendering in `app/index.html`.
- Reference `styles.css` and load or fetch `project-data.json` from the page.
- Implement the data-loading and rendering behavior needed to show cards from the JSON.
- Create `.vscode/launch.json` as strict JSON with no comments.
- Configure the launch as `python3 -m http.server 5500`, use `${workspaceFolder}/app` as `cwd`, and open `http://localhost:%s/index.html` through `serverReadyAction`.
- Run syntax and local preview validation and report any remaining risk.

The Coder should use the Designer's layout and styling decisions without changing design intent outside the assigned files.

## File assignments

| File | Owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder, with Designer review | Exact title “Project Pulse”; semantic page structure; stylesheet and data references; visible project cards using `project-card`; status, recent activity, owner, and priority output; loading/error fallback if practical. |
| `app/styles.css` | Designer | Polished dashboard styling, `.dashboard`, `.project-card`, status and priority styles, rounded corners with `border-radius`, depth with `box-shadow`, and responsive behavior. |
| `app/project-data.json` | Coder | Valid JSON with top-level `projects`; provide multiple representative projects, each containing `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Strict launch configuration named “Run Project Pulse Dashboard” that starts the app server in `app/` and opens `http://localhost:%s/index.html`. |

No existing application files are present to preserve. The Orchestrator may create the `app/` directory as part of delegating the Coder task.

## Ordered implementation steps

1. **Confirm requirements and baseline**
   - Read `.github/project-pulse-brief.md`, `.github/steps/3-step.md`, and the relevant agent definitions.
   - Confirm that the only implementation outputs are the three app files and `.vscode/launch.json`.
   - Dependency: none.

2. **Define the data contract**
   - The Coder creates `app/project-data.json` with at least three varied projects.
   - Include string values for `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Use consistent status and priority vocabulary, for example status values such as `Active`, `At risk`, or `Complete`, and priority values such as `High`, `Medium`, or `Low`.
   - Dependency: baseline requirements; no HTML or CSS dependency.
   - This file can start in parallel with the initial visual design.

3. **Define the visual specification**
   - The Designer specifies the `.dashboard` container, page header, responsive project grid, `.project-card` treatment, status badges, owner/priority labels, and narrow-screen behavior.
   - Include enough semantic detail for the Coder to implement the markup and render states.
   - Dependency: no implementation dependency; data field names must be confirmed from the brief.

4. **Implement project cards and rendering**
   - The Coder creates `app/index.html` with the exact title “Project Pulse,” semantic heading structure, a root dashboard element, and a project-card rendering mechanism.
   - The page should render cards from `project-data.json` rather than duplicating all project content as static markup.
   - Display `status`, `recentActivity`, `priority`, and `name` visibly; display `owner` visibly as well.
   - Preserve an empty/failed-load fallback if fetch fails or the projects array is empty.
   - Dependency: data contract and markup design decisions.

5. **Apply the polished responsive styling**
   - The Designer creates `app/styles.css` with `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, responsive columns, strong contrast, readable spacing, and status/priority affordances.
   - The Coder integrates the stylesheet in `app/index.html`.
   - Dependency: HTML structure must exist for final selectors and page structure.

6. **Create the runnable preview configuration**
   - The Coder creates `.vscode/launch.json` with strict JSON and the exact launch name “Run Project Pulse Dashboard.”
   - Configure `cwd` as `${workspaceFolder}/app`, run `python3 -m http.server 5500`, and use `serverReadyAction` to open `http://localhost:%s/index.html`.
   - Dependency: app directory and `app/index.html` must exist.

7. **Integration review and validation**
   - Review all four files together, run local syntax and preview checks, and fix integration mismatches.
   - Dependency: steps 4–6 must be complete.

## Dependencies and sequencing

The critical dependency chain is:

`requirements review -> data contract + design specification -> HTML implementation -> CSS integration + launch configuration -> end-to-end validation`

CSS integration and launch configuration can be prepared only after their target files and selectors exist, while all final validation remains last.

### Work that can run in parallel

- Designer visual specification and Coder data contract work can run in parallel.
- Once the `project-data.json` field contract is agreed, data population can proceed independently of CSS.
- Designer can draft responsive CSS while Coder drafts the HTML and render logic.
- Coder can add the launch configuration after the app directory/index name is known, in parallel with a CSS polish pass.
- A final static review may run alongside launch review if the Orchestrator separates file reads.

The term **parallel** here means independent work streams with no shared file edits; both agents must return integrated outputs for a final Coder review.

### Work that must be sequential

- HTML markup must be known before CSS selectors are finalized against it.
- `app/index.html` must exist before `.vscode/launch.json` can be end-to-end previewed.
- The data contract must be stable before card rendering and field mapping are finalized.
- Final launch validation must follow creation of `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`.
- CSS must not be considered complete until Designer and Coder can verify the card markup and data output together.

## Edge cases and assumptions

- **Browser opening protocol:** The launch server serves from `app/`, not the repository root, so `index.html` is the browser target.
- **Fetch behavior:** If `project-data.json` cannot be loaded, show a concise error rather than an empty-looking dashboard.
- **Empty or malformed data:** Empty arrays should produce a clear no-project state. Expected fields that are missing or invalid should not break card rendering.
- **Long text:** Card names, owner names, activity text, status labels, and priorities must wrap without overlap or horizontal overflow.
- **Status/priority semantics:** Do not rely on color alone; include text labels and sufficient contrast.
- **Narrow screens:** Use a single-column or reflowing layout without clipped controls or cards.
- **Keyboard and semantics:** Use headings and landmark structure; avoid clickable cards unless a real control and keyboard behavior are provided.
- **Relative links:** `index.html` should reference `styles.css` and `project-data.json` with relative paths valid from the app directory.
- **No backend:** Assume static JSON and no API, build step, or framework.
- **No external assets:** Prefer system fonts and local CSS unless repository requirements introduce an external dependency.
- **Data vocabulary:** Status and priority values are not prescribed by the brief, so use consistent human-readable values and make styling robust to capitalization or extra values.

## Validation expectations

### File and syntax validation

- `docs/project-pulse-plan.md` exists and documents Project Pulse, Designer, Coder, dependencies, parallel work, sequential work, all required file assignments, and validation.
- `app/index.html` contains the exact title “Project Pulse.”
- `app/index.html` references `styles.css` and `project-data.json` and renders elements with the `project-card` class.
- `app/styles.css` contains `.dashboard` and `.project-card`; it includes `border-radius`, `box-shadow`, and a responsive layout.
- `app/project-data.json` parses successfully with Python JSON tooling and has a top-level `projects` array.
- Every project object includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` parses as strict JSON and contains the launch name “Run Project Pulse Dashboard.”
- The launch configuration uses `python3 -m http.server 5500`, sets `cwd` to `${workspaceFolder}/app`, and has a server-ready URL of `http://localhost:%s/index.html`.

### Functional and visual validation

- Starting the launch opens `http://localhost:5500/index.html`, not a directory listing.
- Multiple visible project cards appear from the JSON data, with name, owner, status, recent activity, and priority.
- Status and priority remain understandable and visually distinct.
- The dashboard is readable at desktop and narrow viewport widths, with no horizontal overflow.
- Text, badges, focus states, and card boundaries meet basic contrast and accessibility expectations.
- Loading, empty, and fetch-error states are safe and informative if implemented.

### Validation commands

Where available, use the smallest relevant checks rather than modifying or expanding the exercise:

- `python3 -m json.tool app/project-data.json`
- `python3 -m json.tool .vscode/launch.json`
- `python3 -m http.server 5500 --directory app`
- Browser inspection of `http://localhost:5500/index.html`
- Repository script: `bash scripts/validate-exercise.sh`

Stop the preview server after manual review.

## Open questions

- The brief does not prescribe an exact number of projects or exact status/priority values; use a small representative set and consistent styles.
- The brief does not prescribe project-card interactions, filtering, sorting, or navigation. Keep the first implementation static and contributor-friendly unless the Orchestrator later expands scope.
- The brief assumes a browser-compatible static page; no framework or build system should be introduced.
