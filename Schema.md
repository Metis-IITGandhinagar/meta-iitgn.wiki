## V2
```
-- WARNING: This schema is for context only and is not meant to be run.
-- Table order and constraints may not be valid for execution.

CREATE TABLE public.users (
  user_id integer NOT NULL DEFAULT nextval('users_user_id_seq'::regclass),
  name text NOT NULL,
  email text NOT NULL UNIQUE,
  avatar_url text,
  is_banned boolean NOT NULL DEFAULT false,
  last_login_at timestamp without time zone,
  created_at timestamp without time zone NOT NULL DEFAULT now(),
  updated_at timestamp without time zone NOT NULL DEFAULT now(),
  deleted_at timestamp without time zone,
  points integer NOT NULL DEFAULT 0,
  role USER-DEFINED NOT NULL DEFAULT 'normal'::user_role,
  CONSTRAINT users_pkey PRIMARY KEY (user_id)
);
CREATE TABLE public.live_pages (
  page_id integer NOT NULL DEFAULT nextval('live_pages_page_id_seq'::regclass),
  title text,
  slug text NOT NULL UNIQUE,
  content text,
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  original_author_id integer NOT NULL,
  contributors jsonb,
  created_at timestamp without time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at timestamp without time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_by integer,
  deleted_at timestamp without time zone,
  version integer,
  CONSTRAINT live_pages_pkey PRIMARY KEY (page_id),
  CONSTRAINT live_pages_original_author_id_fkey FOREIGN KEY (original_author_id) REFERENCES public.users(user_id),
  CONSTRAINT live_pages_updated_by_fkey FOREIGN KEY (updated_by) REFERENCES public.users(user_id)
);
CREATE TABLE public.pending_pages (
  pending_id integer NOT NULL DEFAULT nextval('pending_pages_pending_id_seq'::regclass),
  page_id integer,
  title text,
  content text,
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  status USER-DEFINED,
  editor_id integer NOT NULL,
  created_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
  version integer,
  reviewer_id integer,
  CONSTRAINT pending_pages_pkey PRIMARY KEY (pending_id),
  CONSTRAINT pending_pages_editor_id_fkey FOREIGN KEY (editor_id) REFERENCES public.users(user_id),
  CONSTRAINT pending_pages_page_id_fkey FOREIGN KEY (page_id) REFERENCES public.live_pages(page_id),
  CONSTRAINT pending_pages_reviewer_id_fkey FOREIGN KEY (reviewer_id) REFERENCES public.users(user_id)
);
CREATE TABLE public.pending_page_comments (
  comment_id integer NOT NULL DEFAULT nextval('pending_page_comments_comment_id_seq'::regclass),
  pending_id integer NOT NULL,
  user_id integer NOT NULL,
  content text NOT NULL,
  created_at timestamp without time zone NOT NULL DEFAULT now(),
  updated_at timestamp without time zone NOT NULL DEFAULT now(),
  deleted_at timestamp without time zone,
  CONSTRAINT pending_page_comments_pkey PRIMARY KEY (comment_id),
  CONSTRAINT pending_page_comments_pending_id_fkey FOREIGN KEY (pending_id) REFERENCES public.pending_pages(pending_id),
  CONSTRAINT pending_page_comments_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.users(user_id)
);
CREATE TABLE public.revision_pages (
  revision_id integer NOT NULL DEFAULT nextval('revision_pages_revision_id_seq'::regclass),
  page_id integer NOT NULL,
  created_by_user_id integer NOT NULL,
  commit_message text,
  title text,
  slug text NOT NULL,
  content text,
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  original_author_id integer NOT NULL,
  contributors jsonb,
  created_at timestamp without time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at timestamp without time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_by integer,
  deleted_at timestamp without time zone,
  version integer,
  CONSTRAINT revision_pages_pkey PRIMARY KEY (revision_id),
  CONSTRAINT revision_pages_original_author_id_fkey FOREIGN KEY (original_author_id) REFERENCES public.users(user_id),
  CONSTRAINT revision_pages_page_id_fkey FOREIGN KEY (page_id) REFERENCES public.live_pages(page_id),
  CONSTRAINT revision_pages_created_by_user_id_fkey FOREIGN KEY (created_by_user_id) REFERENCES public.users(user_id)
);
CREATE TABLE public.media_assets (
  media_id integer NOT NULL DEFAULT nextval('media_assets_media_id_seq'::regclass),
  user_id integer NOT NULL,
  file_url text NOT NULL,
  file_type text,
  file_size integer,
  created_at timestamp without time zone NOT NULL DEFAULT now(),
  updated_at timestamp without time zone NOT NULL DEFAULT now(),
  deleted_at timestamp without time zone,
  CONSTRAINT media_assets_pkey PRIMARY KEY (media_id),
  CONSTRAINT media_assets_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.users(user_id)
);
CREATE TABLE public.bookmarks (
  bookmark_id integer NOT NULL DEFAULT nextval('bookmarks_bookmark_id_seq'::regclass),
  user_id integer NOT NULL,
  page_id integer NOT NULL,
  created_at timestamp without time zone NOT NULL DEFAULT now(),
  updated_at timestamp without time zone NOT NULL DEFAULT now(),
  CONSTRAINT bookmarks_pkey PRIMARY KEY (bookmark_id),
  CONSTRAINT bookmarks_user_id_fkey FOREIGN KEY (user_id) REFERENCES public.users(user_id),
  CONSTRAINT bookmarks_page_id_fkey FOREIGN KEY (page_id) REFERENCES public.live_pages(page_id)
);
CREATE TABLE public.page_links (
  link_id integer NOT NULL DEFAULT nextval('page_links_link_id_seq'::regclass),
  source_page_id integer NOT NULL,
  target_page_id integer NOT NULL,
  created_at timestamp without time zone NOT NULL DEFAULT now(),
  updated_at timestamp without time zone NOT NULL DEFAULT now(),
  CONSTRAINT page_links_pkey PRIMARY KEY (link_id),
  CONSTRAINT page_links_source_page_id_fkey FOREIGN KEY (source_page_id) REFERENCES public.live_pages(page_id),
  CONSTRAINT page_links_target_page_id_fkey FOREIGN KEY (target_page_id) REFERENCES public.live_pages(page_id)
);
CREATE TABLE public.audit_logs (
  log_id integer NOT NULL DEFAULT nextval('audit_logs_log_id_seq'::regclass),
  actor_id integer NOT NULL,
  action text NOT NULL,
  table_name text NOT NULL,
  record_id integer NOT NULL,
  ip_address text,
  created_at timestamp without time zone NOT NULL DEFAULT now(),
  CONSTRAINT audit_logs_pkey PRIMARY KEY (log_id),
  CONSTRAINT audit_logs_actor_id_fkey FOREIGN KEY (actor_id) REFERENCES public.users(user_id)
);
CREATE TABLE public.categories (
  category_id integer NOT NULL DEFAULT nextval('categories_category_id_seq'::regclass),
  slug text NOT NULL,
  name text NOT NULL,
  description text NOT NULL,
  total_articles integer NOT NULL DEFAULT 0,
  created_at timestamp without time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at timestamp without time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT categories_pkey PRIMARY KEY (category_id)
);

```


## V1 OUTDATED

```
Enum user_role {
  Bronze
  Silver
  Gold
  Platinum
  Diamond
  Stardust
  Singularity
}

Enum pending_status {
  draft
  in_review
  approved
  rejected
}

Table live_pages [headercolor: #175e7a] {
  page_id integer [ pk, increment, not null ]
  title varchar
  slug varchar [ not null, unique ]
  content text
  metadata jsonb [ not null, default: '{}' ]
  original_author_id integer [ not null ]
  contributors jsonb
  created_at timestamp [ not null ]
  updated_at timestamp [ not null ]
  updated_by integer
  deleted_at timestamp
  version integer

  indexes {
    (slug) [ name: 'live_pages_index_0' ]
    (metadata) [ name: 'live_pages_metadata_gin', note: 'Requires GIN index in Postgres' ]
  }
}

Table pending_pages [headercolor: #175e7a, note: 'Strictly non-editable'] {
  pending_id integer [ pk, increment, not null ]
  page_id integer
  title varchar
  content text
  metadata jsonb [ not null, default: '{}' ]
  status pending_status
  editor_id integer [ not null ]
  created_at timestamp
  version integer
  reviewer_id integer

  indexes {
    (status) [ name: 'pending_pages_index_0' ]
  }
}

Table pending_page_comments [headercolor: #175e7a] {
  comment_id integer [ pk, increment, not null ]
  pending_id integer [ not null ]
  user_id integer [ not null ]
  content text [ not null ]
  created_at timestamp [ not null, default: `now()` ]
  updated_at timestamp [ not null, default: `now()` ]
  deleted_at timestamp
}

Table users [headercolor: #175e7a] {
  user_id integer [ pk, increment, not null ]
  name varchar [ not null ]
  role user_role [ not null, default: 'Bronze' ]
  email varchar [ not null, unique ]
  avatar_url varchar
  is_banned boolean [ default: false ]
  last_login_at timestamp
  created_at timestamp [ not null, default: `now()` ]
  updated_at timestamp [ not null, default: `now()` ]
  deleted_at timestamp
}

Table revision_pages [headercolor: #175e7a] {
  revision_id integer [ pk, increment, not null ]
  page_id integer [ not null ]
  created_by_user_id integer [ not null ]
  commit_message varchar
  title varchar
  slug varchar [ not null ]
  content text
  metadata jsonb [ not null, default: '{}' ]
  original_author_id integer [ not null ]
  contributors jsonb
  created_at timestamp [ not null ]
  updated_at timestamp [ not null ]
  updated_by integer
  deleted_at timestamp
  version integer
}

Table media_assets [headercolor: #175e7a] {
  media_id integer [ pk, increment, not null ]
  user_id integer [ not null ]
  file_url varchar [ not null ]
  file_type varchar 
  file_size integer 
  created_at timestamp [ not null, default: `now()` ]
  updated_at timestamp [ not null, default: `now()` ]
  deleted_at timestamp
}

Table bookmarks [headercolor: #175e7a] {
  bookmark_id integer [ pk, increment, not null ]
  user_id integer [ not null ]
  page_id integer [ not null ]
  created_at timestamp [ not null, default: `now()` ]
  updated_at timestamp [ not null, default: `now()` ]

  indexes {
    (user_id, page_id) [ unique, name: 'unique_user_bookmark' ]
  }
}

Table page_links [headercolor: #175e7a] {
  link_id integer [ pk, increment, not null ]
  source_page_id integer [ not null ]
  target_page_id integer [ not null ]
  created_at timestamp [ not null, default: `now()` ]
  updated_at timestamp [ not null, default: `now()` ]
  
  indexes {
    (source_page_id, target_page_id) [ unique, name: 'unique_page_link' ]
  }
}

// --- NEW: AUDIT LOGS ---
Table audit_logs [headercolor: #175e7a] {
  log_id integer [ pk, increment, not null ]
  actor_id integer [ not null ] 
  action varchar [ not null ] 
  table_name varchar [ not null ] 
  record_id integer [ not null ] 
  ip_address varchar
  created_at timestamp [ not null, default: `now()` ]

  indexes {
    (actor_id) [ name: 'idx_audit_actor' ]
    (table_name, record_id) [ name: 'idx_audit_target' ]
  }
}


// --- RELATIONSHIPS ---

Ref fk_live_pages_original_author_id_users {
  live_pages.original_author_id > users.user_id [ delete: no action, update: no action ]
}

Ref fk_live_pages_updated_by_users {
  live_pages.updated_by > users.user_id [ delete: no action ]
}

Ref fk_pending_pages_reviewer_id_users {
  pending_pages.reviewer_id > users.user_id [ delete: no action, update: no action ]
}

Ref fk_pending_pages_editor_id_users {
  pending_pages.editor_id > users.user_id [ delete: no action, update: no action ]
}

Ref fk_rollback_pages_original_author_id_users {
  revision_pages.original_author_id > users.user_id [ delete: no action, update: no action ]
}

Ref fk_revision_created_by {
  revision_pages.created_by_user_id > users.user_id [ delete: no action ]
}

Ref fk_rollback_pages_page_id_live_pages {
  revision_pages.page_id > live_pages.page_id [ delete: no action, update: no action ]
}

Ref fk_pending_pages_page_id_live_pages {
  pending_pages.page_id > live_pages.page_id [ delete: no action, update: no action ]
}

Ref fk_comments_pending_id {
  pending_page_comments.pending_id > pending_pages.pending_id [ delete: cascade ]
}

Ref fk_comments_user_id {
  pending_page_comments.user_id > users.user_id [ delete: cascade ]
}

Ref fk_media_user_id {
  media_assets.user_id > users.user_id [ delete: no action ]
}


Ref fk_bookmarks_user_id {
  bookmarks.user_id > users.user_id [ delete: cascade ]
}

Ref fk_bookmarks_page_id {
  bookmarks.page_id > live_pages.page_id [ delete: cascade ]
}

Ref fk_page_links_source_id {
  page_links.source_page_id > live_pages.page_id [ delete: cascade ]
}

Ref fk_page_links_target_id {
  page_links.target_page_id > live_pages.page_id [ delete: cascade ]
}

Ref fk_audit_logs_actor_id {
  audit_logs.actor_id > users.user_id [ delete: no action ]
}
```