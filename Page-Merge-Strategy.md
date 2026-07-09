This is a highly robust architecture. By keeping the main document table entirely clean and utilizing a staging table for pending edits, you are building exactly how professional Content Management Systems handle staging and production environments.

Here is the clean, step-by-step outline of your workflow and how data moves through the system:


## 1. The Core Storage State (DB Schema)
Your database is cleanly separated into three distinct zones:

| Table Name | Content & Purpose |
| :--- | :--- |
| **`pages`** | The single source of truth for readers. It holds the absolute current, pristine Markdown. No pending tags or unreviewed text exist here. |
| **`pending_edits`** | A separate staging queue. It holds full-text snapshots of unreviewed work. |
| **`revisions`** | The immutable history log. It only contains finalized, accepted snapshots. |

## 2. The Editing Workflow (The Stack)
* **Editor A's Turn:** Editor A opens the page, makes a change, and hits submit. This does not touch `pages`. It creates *Pending Edit 1* in the `pending_edits` table.
* **Editor B's Turn:** Editor B clicks edit. The system queries the database and serves them the text from *Pending Edit 1*, not the live page.
* **Stacking:** Editor B makes their changes on top of Editor A's unreviewed work and submits. This creates *Pending Edit 2*. You now have a chronological chain of unreviewed edits.

## 3. The Review Process (Resolution)
The reviewer opens the "Changes Tab" and compares the stacked `pending_edits` against the clean `pages` baseline.
* **Clean Merge (No Intersection):** If Editor A changed the header and Editor B changed the footer, their edits do not clash mathematically. The reviewer can batch-accept both seamlessly.
* **Conflict Merge (Intersection):** If Editor B overwrote the exact same sentence Editor A was trying to fix, the reviewer must make a choice. They can accept only the first edit (discarding B's overwrite), or accept both (which approves Editor B's final, stacked version that modified Editor A's work).

## 4. Acceptance and Versioning (The Commit)
Once the reviewer makes their decision and clicks "Approve", the following happens:
* The final, resolved Markdown string overwrites the text in the `pages` table.
* A new snapshot of this approved text is instantly injected into the `revisions` table.
* The processed rows in the `pending_edits` table flagged to clear the queue.
* **Rollbacks:** Because the `revisions` table only updates upon acceptance, users can only roll back to previously approved, stable states.

## 5. Optional Maintenance (DB Pruning)
To prevent infinite database bloat over years of editing, a background cron job handles flattening.
* **The Pruning Logic:** You can set a rule to keep every individual revision for the last 30 days, but flatten older history by keeping only one cumulative revision per week (or per month), purging the micro-revisions in between.