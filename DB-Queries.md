Here is the complete SQL master sheet for your backend API, mapped directly to your DBML schema and incorporating the Optimistic Locking workflow.
These queries are optimized for PostgreSQL, utilizing its native JSONB operators and transactional integrity.
### 1. User Management (Auth & Profiles)
**Create a New User (Registration)**
```sql
INSERT INTO users (name, role, email, avatar_url) 
VALUES ('Jane Doe', 'Bronze', 'jane@example.com', 'https://cdn.url/avatar.jpg')
RETURNING user_id, role;

```
**Record a Login & Fetch Profile**
```sql
UPDATE users 
SET last_login_at = NOW() 
WHERE email = 'jane@example.com' 
RETURNING user_id, name, role, is_banned;

```
### 2. The Core Reading Experience (Live Pages)
**Fetch an Article by Slug**
Includes the original author's name and ensures the page isn't soft-deleted.
```sql
SELECT 
  lp.page_id, lp.title, lp.content, lp.metadata, lp.version, lp.updated_at,
  u.name AS author_name
FROM live_pages lp
JOIN users u ON lp.original_author_id = u.user_id
WHERE lp.slug = 'api-guidelines' AND lp.deleted_at IS NULL;

```
**Search Pages by JSONB Tag (Using GIN Index)**
```sql
SELECT page_id, title, slug 
FROM live_pages 
WHERE metadata->'tags' @> '["FastAPI"]' 
  AND deleted_at IS NULL;

```
### 3. The Editing Workflow (Optimistic Locking)
**Step A: Fetch for Editing**
The frontend requests this to populate the text editor and grab the version.
```sql
SELECT page_id, title, content, metadata, version 
FROM live_pages 
WHERE page_id = 42;

```
**Step B: API Logic Check (Application Layer)**
*The API compares the frontend's base_version against the DB's version. If they match, execute Step C.*
**Step C: Submit the Pending Edit**
```sql
INSERT INTO pending_pages (
  page_id, title, content, metadata, status, editor_id, version
) VALUES (
  42, 'Updated API Guidelines', '## New Content...', '{"tags": ["API"]}'::jsonb, 
  'draft', 105, 5 -- 5 is the base_version they edited against
) RETURNING pending_id;

```
**Fetch the "Changes Tab" for Reviewers**
Get all unreviewed drafts stacked against a specific page.
```sql
SELECT pp.pending_id, pp.title, pp.created_at, pp.version, u.name AS editor_name
FROM pending_pages pp
JOIN users u ON pp.editor_id = u.user_id
WHERE pp.page_id = 42 AND pp.status = 'draft'
ORDER BY pp.created_at ASC;

```
### 4. The Publishing Cycle (Transactions & History)
When a Reviewer hits "Approve", the backend executes this atomic transaction to merge the draft, backup the history, and clear stale edits.
**The Master Publish Transaction**
```sql
BEGIN;

-- 1. Backup the CURRENT live state into the revisions table
INSERT INTO revision_pages (
  page_id, created_by_user_id, commit_message, title, slug, content, metadata, 
  original_author_id, contributors, created_at, updated_at, version
)
SELECT 
  page_id, 42, 'System auto-backup prior to v6 publish', title, slug, content, 
  metadata, original_author_id, contributors, created_at, updated_at, version
FROM live_pages WHERE page_id = 42;

-- 2. Overwrite the live page with the pending content and BUMP VERSION
UPDATE live_pages 
SET 
  title = (SELECT title FROM pending_pages WHERE pending_id = 18),
  content = (SELECT content FROM pending_pages WHERE pending_id = 18),
  metadata = (SELECT metadata FROM pending_pages WHERE pending_id = 18),
  updated_at = NOW(),
  updated_by = 42, -- Reviewer ID
  version = version + 1 -- The critical lock bump
WHERE page_id = 42;

-- 3. Mark this specific draft as approved
UPDATE pending_pages SET status = 'approved', reviewer_id = 42 WHERE pending_id = 18;

-- 4. Mark all other competing drafts for this page as stale/rejected
UPDATE pending_pages 
SET status = 'rejected' 
WHERE page_id = 42 
  AND status = 'draft' 
  AND pending_id != 18;

-- 5. Log the action
INSERT INTO audit_logs (actor_id, action, table_name, record_id)
VALUES (42, 'PUBLISHED_EDIT', 'live_pages', 42);

COMMIT;

```
**Fetch Page History**
```sql
SELECT revision_id, version, updated_at, commit_message 
FROM revision_pages 
WHERE page_id = 42 
ORDER BY version DESC;

```
### 5. Social & Graph Interactions
**Toggle a Bookmark (Upsert)**
Prevents duplicate bookmark errors if the user clicks rapidly.
```sql
INSERT INTO bookmarks (user_id, page_id) 
VALUES (105, 42)
ON CONFLICT (user_id, page_id) DO NOTHING;

```
**Fetch User's Reading List**
```sql
SELECT lp.title, lp.slug, b.created_at 
FROM bookmarks b
JOIN live_pages lp ON b.page_id = lp.page_id
WHERE b.user_id = 105
ORDER BY b.created_at DESC;

```
**Insert Page Linking (Internal Graph)**
When the parser detects [Link](slug) in the markdown, update the graph map.
```sql
INSERT INTO page_links (source_page_id, target_page_id) 
VALUES (42, 99)
ON CONFLICT (source_page_id, target_page_id) DO NOTHING;

```
### 6. Media & Moderation
**Track Uploaded Media**
```sql
INSERT INTO media_assets (user_id, file_url, file_type, file_size) 
VALUES (105, 'https://storage/img.png', 'image/png', 2048) 
RETURNING media_id;

```
**Soft Delete a Page (Admin Action)**
```sql
UPDATE live_pages 
SET deleted_at = NOW(), updated_by = 999 
WHERE page_id = 42;

INSERT INTO audit_logs (actor_id, action, table_name, record_id)
VALUES (999, 'SOFT_DELETE', 'live_pages', 42);

```
**View Audit Trail for a User**
```sql
SELECT action, table_name, record_id, created_at 
FROM audit_logs 
WHERE actor_id = 105 
ORDER BY created_at DESC LIMIT 50;

```