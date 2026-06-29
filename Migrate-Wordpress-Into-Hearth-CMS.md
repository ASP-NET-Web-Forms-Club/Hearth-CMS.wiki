## Migrating content in via the API (WordPress & batch import)

The CMS exposes a small HTTP API that a migration tool (or any script/agent) can drive to create posts, upload media, and create categories autonomously — for example to move a WordPress site over. The recommended flow is: convert each article to **Markdown**, upload its images first so you know their final URLs, rewrite the image links in the Markdown to those URLs, then create the post.

### Media path format

All imported media is stored under a predictable, date-based path:

```
/media/{year}/{month}/{media_filename}
```

The month is always two digits (e.g. `/media/2026/06/photo.jpg`). Because the year and month are supplied by you on upload, the tool can compute the final URL of every image *before* uploading and rewrite the article body up front.

### Endpoints

| Purpose | Method & URL | Body |
| --- | --- | --- |
| Upload image(s) | `POST /api/migration-import` | `multipart/form-data` |
| Create / update category | `POST /api/admin/categories` | `multipart/form-data` or form-encoded |
| Create / update post | `POST /api/admin/posts` | `multipart/form-data` or form-encoded |

Every endpoint returns JSON. Success looks like `{ "success": true, … }`; failures return `{ "success": false, "message": "…" }` with an HTTP 4xx/5xx status.

### 1. Upload images — `/api/migration-import`

Send the file part(s) plus the target year and month. The response gives you the final root-relative `url` of each file to drop back into your Markdown.

| Field | Notes |
| --- | --- |
| `filebytes` | The file part. Send several file parts in one request to upload many at once. |
| `year` | 4-digit year, e.g. `2026`. |
| `month` | 1–2 digit month, e.g. `6` or `06` (normalised to two digits). |
| `filename` | Optional desired name. For multi-file requests, repeat the field index-aligned with the files; omitted entries fall back to the uploaded part's own name. |
| `build_thumbnail` | Optional `true`/`1` to queue a background thumbnail. |

Allowed image types: `.jpg .jpeg .png .gif .webp .svg .bmp .ico`. Names are sanitized, and a collision in the same folder appends `-2`, `-3`, …. Use this for both **feature/cover images** and **in-line article images** — they all land in the same `/media/{year}/{month}/` tree.

### 2. Categories — `/api/admin/categories`

Posts reference a category by numeric id. Before creating posts, you need each category's id. There are two ways to get it:

**List existing categories** — send `action=list` to discover ids, names and slugs (useful for mapping WordPress categories and for re-runs):

```json
{
  "success": true,
  "data": {
    "count": 2,
    "categories": [
      { "id": 1, "name": "News", "slug": "news", "description": "", "sort_order": 0, "post_count": 12 },
      { "id": 2, "name": "Guides", "slug": "guides", "description": "", "sort_order": 0, "post_count": 5 }
    ]
  }
}
```

**Create a category** — send `action=save`. Keep the returned id.

| Field | Notes |
| --- | --- |
| `action` | `list` to read all; `save` to create/update. |
| `name` | Required for `save`. The display name. |
| `slug` | Optional; auto-derived from the name when omitted. |
| `description`, `cover_image`, `sort_order` | Optional. |

`save` returns `{ "success": true, "data": { "id": <categoryId>, "slug": "…" } }`. Use that `id` as `category_id` when creating posts.

If a category with the same slug already exists, `save` does **not** create a duplicate: it returns `{ "success": false, "existing_id": <id>, "existing_slug": "…", "existing_name": "…" }`. An importer can simply reuse `existing_id`, which makes re-running the migration safe.

### 3. Create the post — `/api/admin/posts`

| Field | Notes |
| --- | --- |
| `action` | `save` |
| `title` | Required. |
| `content` | The article body (your converted Markdown, with image URLs already rewritten to `/media/…`). |
| `content_format` | `markdown` to store and render the body as Markdown (anything else is treated as `html`). |
| `slug` | Optional; auto-derived from the title when omitted. Must be unique. |
| `excerpt` | Optional plain-text summary (Markdown/HTML is stripped). |
| `cover_image` | The feature image URL, e.g. the `/media/…` URL returned in step 1. |
| `category_id` | Numeric category id (`0` = uncategorized). An id that doesn't resolve is treated as uncategorized. |
| `is_published` | `1` to publish, `0` for draft. |
| `date_published` | Optional explicit publish date (preserve the original WordPress date here). Parsed as a date/time, e.g. `2024-03-15` or `2024-03-15 09:30:00`. When omitted on a published post, the current time is stamped. |
| `layout` | Optional: `split` (default) or `stack`. |

To *update* an existing post instead of creating one, include its `id`.

### ⚠️ Authentication — required for the import to work

Every API endpoint above is protected exactly like the rest of the admin: the request must be **authenticated**. A migration tool posting autonomously has no login session, so by default these calls are rejected with `401 Not signed in`. There are three ways to let an automated importer through:

- **API token (recommended for unattended / agent-driven posting).** In [Settings](/admin/settings) → **API access token**, generate a token and copy it. Send it with each API request as the `X-Api-Token` header, or as an `api_token` query-string or form field. The CMS checks it alongside the normal login, so a script, an unattended pipeline, or an AI agent submitting via an MCP/tool call can post **without Dev Mode and without a human login**.

  ```powershell
  # PowerShell example: post an article with the token in a header
  $headers = @{ "X-Api-Token" = "YOUR_TOKEN_HERE" }
  $form = @{
      action         = "save"
      title          = "My migrated article"
      content        = "# Hello`n`nBody in **Markdown**..."
      content_format = "markdown"
      is_published   = "1"
      date_published = "2024-03-15 09:30:00"
      cover_image    = "/media/2024/03/feature.jpg"
  }
  Invoke-RestMethod -Uri "https://your-site/api/admin/posts" -Method Post -Headers $headers -Form $form
  ```

  > ⚠️ Treat the token like a password: it grants full admin-level create/modify access. Prefer the header over the query string (query strings can end up in server logs). Always serve the API over HTTPS, and regenerate the token if it may have leaked — regenerating invalidates the old one immediately.

- **Enable Dev Mode** (simplest for a local, one-off migration). In [Settings](/admin/settings) → **Dev / Testing**, turn on *Dev Mode*. While it's on, the request pipeline auto-logs the first admin user, so API calls succeed **without login credentials**. Run your import, then **turn Dev Mode back off**.

  > ⚠️ Never leave Dev Mode enabled on a public/production site — with it on, anyone who reaches an admin or API URL is treated as the admin, with no password. Do the migration locally, or take the site offline for the duration.

- **Authenticate the request yourself.** Your tool can instead carry a valid admin session — for example by performing the normal login first and reusing the session cookie on subsequent API calls.

### Building the client (MCP tool / PowerShell)

The CMS side is now complete: predictable endpoints, a media path it understands, and token auth for unattended callers. The remaining work is on *your* side — a small client that speaks this protocol: it converts each article to Markdown, uploads the images (`/api/migration-import`), rewrites the in-line and feature image URLs to the returned `/media/…` paths, then creates the post (`/api/admin/posts`), sending the API token on every request. That client can be a custom MCP server tool, a PowerShell script, or any HTTP client.