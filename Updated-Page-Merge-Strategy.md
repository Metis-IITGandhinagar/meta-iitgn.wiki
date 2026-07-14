## 1. The Database Schema

The system maintains three distinct tables to separate live content, works-in-progress, and historical backups.

* **`live_pages`**: The published Markdown served to readers. (Read-only for the public).
* **`pending_pages`**: Holds exactly **one** active draft per page. Must contain a `version_id` integer tracking its current state.
* **`revision_pages`**: The immutable history log of previously approved page states used for rollbacks.

## 2. The Editing Workflow

All edits are applied to the single active draft in `pending_pages`, never directly to the live page.

* **The Fetch:** When a user clicks "Edit," the server queries `pending_pages`. It returns the current Markdown text alongside its exact `version_id` (e.g., Version 4).
* **The Client State:** The frontend invisibly holds onto this `version_id` while the user types in their browser.
* **The Submit:** When the user clicks save, the client sends a `POST` request containing both their updated Markdown and the original `version_id` (Version 4).

## 3. The Concurrency Gatekeeper

Before the database saves *anything*, the backend intercepts the request and strictly compares the submitted version against the current version in `pending_pages`.

* **The Match (Success):** If the submitted version matches the database version (both are Version 4), no one else has edited the page. The server accepts the payload, updates the text in `pending_pages`, and increments the database `version_id` by 1 (becoming Version 5).
* **The Mismatch (Rejection):** If the database version is higher than the submitted version (e.g., database is Version 5, but user submitted Version 4), another user saved an edit first. The server rejects the request entirely (returning a `409 Conflict`) to prevent overwriting the newer work.

## 4. The Review & Publish Process

Because all concurrency conflicts are blocked at the save phase, the review phase is completely linear.

* **Compare:** The reviewer views a simple A/B diff between the single active row in `pending_pages` and the published baseline in `live_pages`.
* **Approve:** Once accepted, the text from `pending_pages` overwrites the text in `live_pages`.
* **Archive:** A snapshot of this newly published text is instantly injected into `revision_pages` as a permanent backup.

## 5. The Creation Workflow (Additional Constraint)

1. **The Blank Canvas:** A user clicks "Create New Page," writes their initial content, and hits save.
2. **The First Draft:** This creates a brand new row in `pending_pages` with `version_id = 1`. (At this moment, this page ID does not exist in `live_pages` or `revision_pages`).
3. **The Review:** The reviewer looks at the draft. Because there is no existing live page to compare it to, the A/B diff simply shows 100% new text. They click Approve.
4. **The Genesis Commit (The Database Action):** * The system executes an `INSERT` into `live_pages` (rather than an `UPDATE`, since the row didn't exist yet).
* The system instantly executes an `INSERT` into `revision_pages`. This creates the immutable "Revision 1"—the absolute baseline of the article.

