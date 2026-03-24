<!-- last-updated: 2026-03-20 -->
# Omnichat CMS — Functional Specification

**Version:** 1.0
**Last Updated:** 2026-03-17
**Prepared by:** GreenTomato
**Status:** Draft
**Reference Documents:** specification.md (Section 6), CMS_bestpractice.md, cyber_security_bestpractice.md, design-system.md

---

## Table of Contents

1. [Overview](#1-overview)
2. [System Architecture](#2-system-architecture)
3. [Authentication & Authorization](#3-authentication--authorization)
4. [Content Model](#4-content-model)
5. [Content Workflow](#5-content-workflow)
6. [Content Preview](#6-content-preview)
7. [Content Scheduling](#7-content-scheduling)
8. [Media Management](#8-media-management)
9. [Multilingual Content](#9-multilingual-content)
10. [Page Builder / Widget System](#10-page-builder--widget-system)
11. [SEO Management](#11-seo-management)
12. [CMS UI/UX Requirements](#12-cms-uiux-requirements)
13. [API Specification](#13-api-specification)
14. [Audit Logging](#14-audit-logging)
15. [Security Requirements](#15-security-requirements)
16. [Performance Requirements](#16-performance-requirements)
17. [Database Schema](#17-database-schema)

---

## 1. Overview

### 1.1 Purpose

This document defines the functional specification for the Omnichat Content Management System (CMS). The CMS is a custom-built, headless content management platform that enables non-technical content editors to create, preview, schedule, and publish content across the Omnichat website in 7 language/region variants without developer intervention.

### 1.2 Scope

The CMS manages content for up to 33 website pages, each assembled from up to 33 widget types. It provides a maker-checker approval workflow, media management, multilingual content independence, content scheduling, preview capabilities, and a full audit trail. The CMS does not manage the Omnichat product application itself — only the public-facing marketing website at omnichat.ai.

### 1.3 Target Users

| Role | Description | Typical User |
|---|---|---|
| **Super Admin** | Full access: user management, site settings, all content CRUD, publish, scheduling, widget configuration | Engineering lead, CTO |
| **Admin** | Content CRUD, publish, scheduling across all languages. Cannot manage users or site settings | Marketing manager, content lead |
| **Normal User** | Create and edit draft content only. Can submit for review. Cannot publish or schedule | Content writers, translators, regional editors |

### 1.4 Tech Stack

| Layer | Technology |
|---|---|
| Backend runtime | Node.js (TypeScript) |
| Database | PostgreSQL (with PgBouncer connection pooling) |
| Cache | Redis (L2 cache + session store + content locking) |
| API protocol | REST (JSON) |
| Architecture | Headless — CMS exposes APIs consumed by the Next.js frontend |
| Frontend (CMS admin) | React SPA (TypeScript) |
| Media storage | CDN (S3-compatible object storage) |
| Search | PostgreSQL full-text search (v1.0); Elasticsearch optional (v1.1) |

### 1.5 Key Design Decisions

1. **Headless architecture** — The CMS exposes a Content Delivery API for the public website and a separate Admin API for CMS editors. The CMS never renders public-facing HTML.
2. **Three-role model** — Super Admin, Admin, Normal User (with maker-checker separation enforced within the Normal User tier and between roles).
3. **Per-language content independence** — Each language variant is a fully independent content tree. Editing EN never affects zh-TW.
4. **Section-level batch workflow** — Editors submit, approve, reject, and publish entire sections atomically, not just individual fields.
5. **Immutable audit log** — Every content and administrative action is logged with full before/after values.

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CDN (CloudFront / Cloudflare)            │
│   Static assets, media variants, public API edge caching        │
└───────────────┬──────────────────────┬──────────────────────────┘
                │                      │
                ▼                      ▼
┌───────────────────────┐  ┌───────────────────────────────────┐
│   Next.js Frontend    │  │   CMS Admin SPA (React)           │
│   (Public Website)    │  │   (Authenticated users only)      │
│   SSR/SSG rendering   │  │   Admin API consumer              │
└───────────┬───────────┘  └──────────────┬────────────────────┘
            │                              │
            ▼                              ▼
┌───────────────────────┐  ┌───────────────────────────────────┐
│  Content Delivery API │  │        CMS Admin API              │
│  /api/public/*        │  │        /api/*                     │
│  Read-only, cached    │  │        Authenticated, read-write  │
│  No auth required     │  │        RBAC enforced              │
└───────────┬───────────┘  └──────────────┬────────────────────┘
            │                              │
            ▼                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Node.js Application Server                 │
│   Controller → Service → Repository → Database               │
│   Middleware: Auth, RBAC, Language Scope, Rate Limit, Audit  │
└──────────┬───────────────────┬───────────────────┬──────────┘
           │                   │                   │
           ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌───────────────────┐
│  PostgreSQL  │   │    Redis     │   │  Object Storage   │
│  (Primary)   │   │  L2 cache    │   │  (S3 / CDN origin)│
│  PgBouncer   │   │  Sessions    │   │  Media files      │
│              │   │  Locks       │   │                   │
│              │   │  Rate limits │   │                   │
└──────────────┘   └──────────────┘   └───────────────────┘
```

### 2.2 API Structure

| API | Base Path | Auth | Purpose | Caching |
|---|---|---|---|---|
| **Admin API** | `/api/*` | JWT (httpOnly cookie) | Content CRUD, workflow, media, users, settings | None — always fresh |
| **Content Delivery API** | `/api/public/*` | None (public) | Read published content for website rendering | L1 in-process (60s) + L2 Redis (5 min) + CDN edge (5 min) |
| **Preview API** | `/api/preview/*` | Signed JWT token (query param) | Read draft content for preview rendering | None |
| **Health API** | `/api/health` | None | Load balancer / monitoring health check | None |

### 2.3 Caching Strategy

```
Request → L1 In-Process Cache (60s TTL, per-instance)
             ↓ miss
          L2 Redis Cache (5 min TTL, shared across instances)
             ↓ miss
          PostgreSQL (source of truth)
             ↓ response
          Populate L2 → Populate L1 → Return
```

**Cache invalidation:** On any content publish or unpublish event, the service layer issues a targeted cache invalidation for the affected `pageId + sectionId + lang` combination in both L2 Redis and CDN. L1 in-process caches expire naturally via TTL.

**CDN caching for public API:**
- `Cache-Control: public, max-age=300, stale-while-revalidate=60` on Content Delivery API responses.
- `Cache-Control: no-store` on all Admin API and Preview API responses.
- Media assets: `Cache-Control: public, max-age=31536000, immutable` (content-addressed filenames).

### 2.4 Database Schema Overview

| Table | Purpose |
|---|---|
| `content_items` | Current state of every content field (draft + published values, status, workflow metadata) |
| `content_versions` | Append-only version history (snapshot on every publish) |
| `users` | CMS user accounts, roles, language/page permissions |
| `media` | Media file metadata, CDN URLs, responsive variant URLs, alt text, usage tracking |
| `audit_logs` | Immutable log of all actions with before/after values |
| `settings` | System settings (language configuration, site-level defaults) |
| `scheduled_actions` | Queued publish/unpublish actions with target datetime |

---

## 3. Authentication & Authorization

### 3.1 Login

- **Method:** Email + password.
- **Password hashing:** Argon2id with recommended parameters (memory: 64 MB, iterations: 3, parallelism: 4). Argon2id is the preferred algorithm per OWASP 2024 guidance; bcrypt (cost factor 12+) is an acceptable fallback.
- **Login endpoint:** `POST /api/auth/login` — accepts `{ email, password }`, returns JWT in httpOnly cookie.
- **No social login or SSO in v1.0.** SSO (SAML/OIDC) deferred to v1.1.

### 3.2 Session Management

| Parameter | Value | Rationale |
|---|---|---|
| Access token lifetime | 15 minutes | Short-lived to limit exposure window |
| Refresh token lifetime | 7 days | Allows persistent sessions with rotation |
| Token storage | `httpOnly`, `Secure`, `SameSite=Strict` cookies | Prevents XSS token theft and CSRF |
| Refresh token rotation | Yes — new refresh token issued on every refresh; old token invalidated | Detects token reuse (compromised token) |
| Session timeout | 60 minutes of inactivity | Configurable in Settings |
| Server-side session store | Redis (tracks active sessions, enables server-side logout) | Immediate invalidation on logout |

**Token refresh flow:**
1. Client sends request with expired access token.
2. Server returns `401 Unauthorized`.
3. Client automatically calls `POST /api/auth/refresh` (refresh token sent via httpOnly cookie).
4. Server validates refresh token, issues new access + refresh token pair, invalidates old refresh token.
5. If refresh token is expired or invalid, client redirects to login.

### 3.3 Account Lockout

| Parameter | Value |
|---|---|
| Max failed attempts | 5 |
| Lockout duration | 15 minutes |
| Tracking key | IP address + username pair (stored in Redis with TTL) |
| Counter reset | On successful login |
| Lockout response | `429 Too Many Requests` with `Retry-After: 900` header |

**Re-auth for sensitive operations:** The following actions require the user to re-enter their password within the last 5 minutes:
- Changing own password
- Creating or deactivating users (Super Admin)
- Modifying site settings (Super Admin)

### 3.4 RBAC: Permission Matrix

| Permission | Super Admin | Admin | Normal User |
|---|---|---|---|
| **Content — Create draft** | Yes | Yes | Yes |
| **Content — Edit draft** | Yes | Yes | Yes (own drafts + assigned) |
| **Content — Submit for review** | Yes | Yes | Yes |
| **Content — Approve** | Yes | Yes | No |
| **Content — Reject** | Yes | Yes | No |
| **Content — Publish** | Yes | Yes | No |
| **Content — Schedule** | Yes | Yes | No |
| **Content — Cancel schedule** | Yes | Yes | No |
| **Content — Rollback** | Yes | Yes | No |
| **Content — Delete** | Yes | Yes | No |
| **Content — View all languages** | Yes | Yes | Scoped to assigned languages |
| **Media — Upload** | Yes | Yes | Yes |
| **Media — Delete** | Yes | Yes | No |
| **Media — Edit metadata** | Yes | Yes | Yes |
| **Preview — Generate token** | Yes | Yes | Yes |
| **Users — Create** | Yes | No | No |
| **Users — Edit** | Yes | No | No |
| **Users — Deactivate** | Yes | No | No |
| **Users — View list** | Yes | No | No |
| **Settings — Site settings** | Yes | No | No |
| **Settings — Language config** | Yes | No | No |
| **Audit log — View** | Yes | Yes | No |
| **Audit log — Export CSV** | Yes | Yes | No |
| **Approval Board — View** | Yes | Yes | Yes (own submissions only) |

### 3.5 Maker-Checker Enforcement

- The user who submits content for review (`maker_id`) **must not** be the same user who approves it (`checker_id`).
- Enforced at the API level: if `request.user.id === content_item.maker_id`, the approve endpoint returns `403 Forbidden` with error code `SELF_APPROVAL_NOT_ALLOWED`.
- The `content_items` table includes a `CHECK (maker_id IS DISTINCT FROM checker_id OR checker_id IS NULL)` constraint as a database-level safeguard.
- Both `maker_id` and `checker_id` are stored on every content item for audit traceability.

### 3.6 Additional Constraints

- The last active Super Admin cannot be deactivated. The API checks the count of active Super Admin users before processing a deactivation request.
- Users cannot deactivate their own accounts.
- Password changes invalidate all existing sessions for that user (all refresh tokens revoked).

---

## 4. Content Model

### 4.1 Content Structure: Page > Section > Field

Content is organised in a three-level hierarchy:

```
Page (e.g., "homepage")
 └── Section (e.g., "hero")
      └── Field (e.g., "headline")
           └── Value per language (e.g., lang: "zh-TW", value: "全渠道商務通訊平台")
```

Each unique combination of `(page_id, section_id, field_id, lang)` is a single content item — the atomic unit of content management.

### 4.2 Content Item Schema

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `page_id` | VARCHAR(50) | Page identifier (e.g., `homepage`, `pricing`, `solutions-customer-service`) |
| `section_id` | VARCHAR(50) | Section within the page (e.g., `hero`, `stats`, `cta`) |
| `field_id` | VARCHAR(50) | Field within the section (e.g., `headline`, `subheadline`, `cta_url`) |
| `lang` | VARCHAR(10) | Language code (e.g., `en`, `zh-hk`, `zh-tw`, `zh-cn`, `en-hk`, `en-sea`, `ja`) |
| `field_type` | VARCHAR(20) | One of: `text`, `rich_text`, `image`, `url`, `number`, `boolean`, `json` |
| `draft` | TEXT | Current draft value (editable) |
| `published` | TEXT | Currently published value (read-only in editor, served via public API) |
| `status` | VARCHAR(20) | Current workflow status: `draft`, `pending`, `approved`, `rejected`, `published`, `scheduled` |
| `version` | INTEGER | Current published version number (increments on publish) |
| `maker_id` | UUID | User who last submitted for review |
| `checker_id` | UUID | User who last approved/rejected |
| `checker_comment` | TEXT | Reviewer's comment (required on rejection) |
| `submitted_at` | TIMESTAMPTZ | Timestamp of last submission |
| `reviewed_at` | TIMESTAMPTZ | Timestamp of last approval/rejection |
| `published_at` | TIMESTAMPTZ | Timestamp of last publish |
| `scheduled_at` | TIMESTAMPTZ | Scheduled publish datetime (null if not scheduled) |
| `created_at` | TIMESTAMPTZ | Record creation timestamp |
| `updated_at` | TIMESTAMPTZ | Last modification timestamp |

**Unique constraint:** `UNIQUE(page_id, section_id, field_id, lang)` — one content item per field per language.

### 4.3 Content Key Naming Convention

Content keys follow the dot-separated pattern: `{page}.{section}.{field}`

Language is a separate dimension, not embedded in the key.

```
Key:      homepage.hero.headline
Language: zh-TW
Status:   pending
```

This pattern enables:
- Querying all languages for a given field: `WHERE page_id = 'homepage' AND section_id = 'hero' AND field_id = 'headline'`
- Querying all fields for a given section + language: `WHERE page_id = 'homepage' AND section_id = 'hero' AND lang = 'zh-TW'`
- Querying all content for a page: `WHERE page_id = 'homepage'`

### 4.4 Supported Field Types

| Field Type | Storage | Validation | Input Component |
|---|---|---|---|
| `text` | Plain text | Max character length, no HTML | Single-line text input |
| `rich_text` | Sanitised HTML | Allowlist of safe HTML tags (h2-h4, p, strong, em, a, ul, ol, li, blockquote, code, img, table) | WYSIWYG editor (TipTap or similar) |
| `image` | Media ID (UUID reference) | Must reference a valid, existing media record | Media picker component |
| `url` | URL string | Valid URL format (https:// required for external) | Text input with URL validation |
| `number` | Numeric string | Numeric value, optional min/max range | Numeric input with step controls |
| `boolean` | `"true"` / `"false"` | Strict boolean string | Toggle switch |
| `json` | JSON string | Valid JSON, validated against widget-specific schema | JSON editor or structured form |

### 4.5 Character Limits by Field Purpose

| Field Purpose | Max Characters | Usage |
|---|---|---|
| `meta_title` | 60 | SEO meta title |
| `meta_description` | 155 | SEO meta description |
| `headline` | 80 | Section headings, hero headlines |
| `cta_text` | 80 | Button labels, CTA text |
| `stat_value` | 80 | Statistic values |
| `subheadline` / `description` | 300 | Section descriptions, card excerpts |
| `rich_text` / `body` | Unlimited | Long-form rich text content |
| `url` | 2048 | URL fields |
| `alt_text` | 125 | Image alt text (recommended max for screen readers) |

Character limits are defined in the content schema (YAML) and enforced both client-side (real-time counter) and server-side (API validation rejects over-limit submissions).

---

## 5. Content Workflow

### 5.1 State Machine — Complete Transition Map

```
                    ┌──────────────────────────────────────┐
                    │                                      │
                    ▼                                      │
              ┌──────────┐    Submit     ┌──────────┐     │
         ┌───▶│  DRAFT   │─────────────▶│ PENDING  │     │
         │    └──────────┘              └────┬─┬───┘     │
         │         ▲                        │ │          │
         │         │                        │ │          │
         │    Cancel Schedule          Approve Reject    │
         │         │                        │ │          │
         │    ┌────┴──────┐    ┌───────────┘ │          │
         │    │ SCHEDULED │    │             │          │
         │    └─────┬─────┘    ▼             ▼          │
         │          │    ┌──────────┐  ┌──────────┐     │
         │   System │    │ APPROVED │  │ REJECTED │─────┘
         │   (cron) │    └────┬─┬───┘  └──────────┘
         │          │         │ │        (Re-submit)
         │          │  Publish │ │ Schedule
         │          │         │ │
         │          ▼         ▼ ▼
         │    ┌───────────────────┐
         └────┤    PUBLISHED      │
              └───────────────────┘
                  (Rollback → creates new DRAFT)
```

### 5.2 All Valid Transitions

| From | To | Action | Who Can Trigger | Conditions |
|---|---|---|---|---|
| `draft` | `pending` | Submit for Review | Any authenticated user (Super Admin, Admin, Normal User) | All fields within character limits; required fields populated |
| `rejected` | `pending` | Re-submit | Any authenticated user | Content must have been edited since rejection |
| `pending` | `approved` | Approve | Super Admin, Admin | Approver must NOT be the submitter (maker != checker) |
| `pending` | `rejected` | Reject | Super Admin, Admin | Rejection comment is **required** (non-empty string) |
| `approved` | `published` | Publish | Super Admin, Admin | None — immediate publish |
| `approved` | `scheduled` | Schedule | Super Admin, Admin | `scheduled_at` must be a future datetime |
| `scheduled` | `published` | Auto-publish | System (background job) | `scheduled_at <= NOW()` |
| `scheduled` | `draft` | Cancel Schedule | Super Admin, Admin | Clears `scheduled_at`, returns to editable draft |
| `published` | `draft` | Rollback | Super Admin, Admin | Creates a new draft version; does NOT modify published value until re-published |

**Invalid transition handling:** Any transition not listed above returns `400 Bad Request` with error code `INVALID_TRANSITION` and a message describing the current status and attempted action.

### 5.3 Maker-Checker Rules

1. The user who submits content (`maker_id`) is recorded at submission time.
2. When an approve request arrives, the API checks: `if (request.user.id === content_item.maker_id) → reject with SELF_APPROVAL_NOT_ALLOWED`.
3. On approval, `checker_id` is set to the approving user's ID.
4. The same maker-checker rule applies to section-level batch operations — the submitter of the batch cannot approve the batch.
5. Super Admins are not exempt from maker-checker rules.

### 5.4 Rejection Workflow

1. Reviewer clicks "Reject" on a pending item or batch.
2. A modal requires the reviewer to enter a rejection comment (minimum 1 character, recommended minimum 10 characters).
3. The API sets `status = 'rejected'`, `checker_id = reviewer`, `checker_comment = comment`, `reviewed_at = NOW()`.
4. The original maker receives a notification (in-app + email if configured).
5. The maker can edit the content and re-submit (`rejected → pending`).
6. Rejection history is preserved in the audit log with the full comment.

### 5.5 Section-Level Batch Operations

Editors can submit, approve, reject, or publish an entire section for a given language in one operation:

```
POST /api/content/:pageId/:sectionId/submit?lang=zh-TW    → submits all draft fields in section
POST /api/content/:pageId/:sectionId/approve?lang=zh-TW   → approves all pending fields in section
POST /api/content/:pageId/:sectionId/reject?lang=zh-TW    → rejects all pending fields in section
POST /api/content/:pageId/:sectionId/publish?lang=zh-TW   → publishes all approved fields in section
```

**Batch rules:**
- All items in the batch must be in the correct source status (e.g., all must be `pending` for an approve batch). If any item is in an invalid status, the entire batch is rejected.
- Batch reject requires a shared rejection comment (applied to all items).
- Each item in the batch is logged as a separate audit entry.
- Batch operations are executed within a database transaction — all succeed or all fail.

### 5.6 Version History

- Version number increments on every **publish** (not on every save).
- On publish, a snapshot of the content value is inserted into the `content_versions` table.
- The last **10 versions** are retained per content item. Older versions are pruned by a background job.
- Rollback: user selects a historical version from the version list. The system creates a new draft with the historical value. The user must then go through the full workflow (submit → approve → publish) to make it live.
- Version comparison: side-by-side diff view showing changes between any two versions.

---

## 6. Content Preview

### 6.1 Preview Architecture

```
CMS Editor ──[click Preview]──▶ Generate signed JWT token
                                   │
                                   ▼
                              Open new browser tab
                              URL: https://omnichat.ai/{lang}/preview/{pageId}?token=xxx
                                   │
                                   ▼
                              Next.js Frontend detects preview mode
                              Fetches draft content from Preview API
                              (instead of published content from Public API)
                                   │
                                   ▼
                              Renders page with draft content + "Preview Mode" banner
```

### 6.2 Preview Token

| Parameter | Value |
|---|---|
| Token type | JWT (signed with HMAC-SHA256) |
| Expiry | 15 minutes |
| Scope | Single `page_id` + single `lang` combination |
| Delivery | URL query parameter (`?token=xxx`) |
| Claims | `{ page_id, lang, user_id, exp, iat }` |

### 6.3 Preview Endpoint

```
GET /api/preview/content/:pageId/:lang?token=xxx
```

- Validates the JWT signature and expiry.
- Validates that the token's `page_id` and `lang` claims match the request parameters.
- Returns the **draft** values for all content items in the requested page + language (regardless of workflow status).
- Returns `401 Unauthorized` if token is expired, invalid, or scope does not match.

### 6.4 Preview UI Integration

- Preview button is visible in the content editor for all roles.
- Button is disabled if no draft content exists for the current page + language.
- Clicking "Preview" generates a token via `POST /api/preview/token` and opens a new tab.
- The preview page displays a sticky banner: "Preview Mode — This content has not been published" with a "Close Preview" button.

---

## 7. Content Scheduling

### 7.1 Date/Time Configuration

- Date/time picker defaults to **HKT (UTC+8)**.
- All `scheduled_at` values are stored in the database as UTC (`TIMESTAMPTZ`).
- The UI displays the scheduled time in HKT with a timezone indicator: "This will publish on 2026-04-01 at 09:00 HKT (UTC+8)".
- Timezone is user-selectable but defaults to HKT for the Omnichat use case.

### 7.2 Scheduling Flow

1. User approves content (or content is already approved).
2. Instead of clicking "Publish Now", user clicks "Schedule".
3. Date/time picker appears. User selects a future date and time.
4. Content status changes to `scheduled`. `scheduled_at` is set.
5. Content appears in the Approval Board with an amber "Scheduled" badge and the scheduled datetime.
6. Content remains editable as a draft **only if** the schedule is cancelled first (`scheduled → draft`).

### 7.3 Publish and Unpublish Scheduling

| Type | Description |
|---|---|
| **Publish schedule** | Content transitions from `scheduled → published` at the scheduled time. Draft value is copied to published value, version is incremented. |
| **Unpublish schedule** | Currently published content is set to `draft` status at the scheduled time. Published value is cleared. Used for time-limited campaigns, seasonal promotions. |

Both types are stored in the `scheduled_actions` table with an `action_type` field (`publish` or `unpublish`).

### 7.4 Background Job Architecture

```
┌─────────────────────────────────────┐
│  Scheduler Worker (runs every 60s)  │
│                                     │
│  1. Query: SELECT * FROM            │
│     scheduled_actions               │
│     WHERE scheduled_at <= NOW()     │
│     AND executed = false            │
│     ORDER BY scheduled_at ASC       │
│     FOR UPDATE SKIP LOCKED          │
│                                     │
│  2. For each action:                │
│     - Execute publish/unpublish     │
│     - Mark action as executed       │
│     - Invalidate caches             │
│     - Insert audit log entry        │
│     - Send notification             │
│                                     │
│  3. All within a transaction        │
└─────────────────────────────────────┘
```

- **Polling interval:** Every 60 seconds (minute-by-minute).
- **Concurrency safety:** `FOR UPDATE SKIP LOCKED` prevents multiple worker instances from processing the same action.
- **Failure handling:** Failed actions are retried up to 3 times with exponential backoff. After 3 failures, the action is marked as `failed` and an alert is sent.

### 7.5 Calendar View

- The CMS admin includes a calendar view (week and month views) showing all scheduled publish and unpublish actions.
- Calendar entries are colour-coded: green for publish, red for unpublish.
- Clicking a calendar entry opens the content item in the editor.
- Filterable by page, language, and action type.

---

## 8. Media Management

### 8.1 Upload Pipeline

```
Client selects file
    │
    ▼
Client-side validation (file type, size preview)
    │
    ▼
POST /api/media/upload (multipart/form-data)
    │
    ▼
Server-side validation:
  ├── MIME type check (magic bytes, not just extension)
  ├── File size check (<= 10 MB)
  ├── File extension allowlist: jpg, jpeg, png, webp, svg, gif
  └── Reject if any check fails → 400 Bad Request
    │
    ▼
Generate UUID filename: {uuid}.{ext}
    │
    ▼
Upload original to CDN/S3 origin
    │
    ▼
Generate responsive variants (async, background job):
  ├── Thumbnail: 200px width (auto height, maintain aspect ratio)
  ├── Medium: 800px width (auto height, maintain aspect ratio)
  └── Original: unchanged
    │
    ▼
Generate modern format variants:
  ├── WebP version of each size variant
  └── AVIF version of each size variant (for supported source formats)
    │
    ▼
Store metadata in database:
  ├── Original filename, UUID filename
  ├── MIME type, file size
  ├── Dimensions (width x height)
  ├── CDN URLs for all variants
  ├── Alt text (required)
  └── Upload user, timestamp
    │
    ▼
Return media record with CDN URLs
```

### 8.2 Responsive Variants

| Variant | Width | Format | Purpose |
|---|---|---|---|
| Thumbnail | 200px | Original + WebP + AVIF | Admin UI thumbnails, grid previews |
| Medium | 800px | Original + WebP + AVIF | Standard content images, mobile display |
| Original | As uploaded | Original + WebP + AVIF | Full-resolution display, desktop hero images |

SVG and GIF files are stored as-is (single variant, no responsive resizing).

### 8.3 File Validation

| Check | Server-Side Enforcement |
|---|---|
| MIME type | Read file magic bytes (first 8-16 bytes) and validate against expected MIME type. Do not rely on `Content-Type` header or file extension alone. |
| File size | Maximum 10 MB per file. Enforced at both Nginx/proxy level (`client_max_body_size`) and application level. |
| Extension | Allowlist: `.jpg`, `.jpeg`, `.png`, `.webp`, `.svg`, `.gif`. All others rejected. |
| Dimensions | Stored in metadata. No maximum enforced, but a warning is shown in the UI for images over 4096px in any dimension. |
| Malware | Optional: integrate with ClamAV or cloud-based scanning service for uploaded files. |

### 8.4 Alt Text Requirement

- Alt text is **required** for all image uploads. The upload API rejects requests with empty `alt_text`.
- Alt text is stored on the media record (default alt text).
- Content items referencing a media file may provide field-level alt text that overrides the default.
- If language-specific alt text is needed, it is stored on the content item (not on the media record).
- Maximum alt text length: 125 characters (recommended best practice for screen readers).

### 8.5 Referential Integrity

- The `media` table includes a `used_in` JSONB column that tracks which `content_item_id` values reference the media file.
- When a content field of type `image` is saved, the system updates `used_in` on both the old and new media records.
- **Deletion protection:** `DELETE /api/media/:id` checks `used_in`. If the array is non-empty, the request is rejected with `409 Conflict` and a response listing the content items that reference the asset.
- Super Admins can force-delete a media item (with confirmation), which nullifies the image reference on all content items.

---

## 9. Multilingual Content

### 9.1 Language Matrix

| # | Language | Region | URL Prefix | Locale Code | Status |
|---|---|---|---|---|---|
| 1 | Traditional Chinese | Hong Kong | `/zh-hk/` | `zh-hk` | In scope |
| 2 | Traditional Chinese | Taiwan | `/zh-tw/` | `zh-tw` | In scope |
| 3 | Simplified Chinese | Mainland China | `/zh-cn/` | `zh-cn` | In scope |
| 4 | English | Hong Kong | `/en-hk/` | `en-hk` | In scope |
| 5 | English | Southeast Asia | `/en-sea/` | `en-sea` | In scope |
| 6 | English | Global (default) | `/en/` | `en` | In scope |
| 7 | Japanese | Japan | `/ja/` | `ja` | In scope |

The language set is stored in the database (Settings table) and is configurable without code deployment. The schema supports N languages (up to 10+) without structural changes.

### 9.2 Per-Language Content Independence

- Each language is a **fully independent content tree**. Changing EN content never auto-modifies zh-TW content.
- Each language has its own workflow status per content item. EN `homepage.hero.headline` can be `published` while zh-TW `homepage.hero.headline` is still `draft`.
- Content items are independent — there is no "source language + translation" model.
- All content queries are scoped by language: `GET /api/content/homepage/hero?lang=zh-TW`.

### 9.3 Language Progress Dashboard

The CMS dashboard displays a language progress overview for each page:

```
Homepage Content Status
─────────────────────────────────────
en         ████████████████████ 100%  (42/42 fields published)
zh-hk      ███████████████░░░░░  75%  (31/42 fields published)
zh-tw      ██████████░░░░░░░░░░  50%  (21/42 fields published)
zh-cn      ████░░░░░░░░░░░░░░░░  20%  (8/42 fields published)
en-hk      ██████████████████░░  90%  (38/42 fields published)
en-sea     ███████████████░░░░░  72%  (30/42 fields published)
ja         ░░░░░░░░░░░░░░░░░░░░   0%  (0/42 fields — not started)
```

- Progress is calculated as: `(fields with status 'published') / (total fields defined in content schema)`.
- Colour coding: green (>80%), amber (40-80%), red (<40%).
- Clicking a progress bar navigates to the page editor filtered for that language.

### 9.4 "Copy from EN" Function

- Available on any content item where the EN version has published content and the target language is empty or in draft.
- Copies the EN published value into the target language's `draft` field.
- Sets status to `draft` — never `pending` or `published`.
- Adds a visual label: "Copied from EN — review required".
- Audit log records the copy action with source and target language.

### 9.5 Staleness Tracking

When a source language field (typically EN) is updated and re-published:
1. The system checks all other language variants for the same content key.
2. Any target language variant that was last published **before** the source's new `published_at` timestamp is flagged as "potentially stale".
3. Stale content items display an amber warning icon in the editor: "Source language (EN) was updated on [date]. This translation may be outdated."
4. The staleness flag is cleared when the target language item is next published.
5. Staleness is informational only — it does not block any workflow actions.

### 9.6 Per-Region Content Variants

Different markets require independent content beyond just language translation:

| Region | Channel Emphasis | Currency | Case Study Focus |
|---|---|---|---|
| Global (EN) | WhatsApp, Instagram | USD | Global brands (Chow Sang Sang, Pandora, Watson's) |
| Hong Kong | WhatsApp, Instagram | HKD | HK-specific brands |
| Taiwan | LINE, Instagram | TWD | Taiwan retail brands |
| Mainland China | WeChat, TikTok | CNY | Mainland brands |
| Japan | LINE, Instagram | JPY | Japan retail brands |
| Southeast Asia | WhatsApp, LINE | SGD/MYR | SEA retail brands |

The CMS supports this by treating each region's content as fully independent — editors can populate entirely different case studies, statistics, and channel-specific messaging per region without constraint.

---

## 10. Page Builder / Widget System

### 10.1 Widget Library (33 Widgets)

| # | Widget | Description | Configurable Fields |
|---|---|---|---|
| 1 | Hero Banner | Full-width banner with heading, subheading, CTA, background image/video | headline, subheadline, cta_text, cta_url, background_image, background_video_url, overlay_opacity |
| 2 | Feature Grid | Grid layout showcasing features with icons and descriptions | section_title, items[].icon, items[].title, items[].description, columns (1/3/6) |
| 3 | Feature Detail | Detailed feature section with image/animation + text | headline, body (rich_text), image, image_position (left/right), cta_text, cta_url |
| 4 | Solution Card List | Cards linking to solution detail pages | section_title, items[].title, items[].description, items[].icon, items[].link_url |
| 5 | Case Study Card | Thumbnail, title, excerpt, link to full case study | image, title, excerpt, client_name, industry_tag, link_url |
| 6 | Testimonial Carousel | Client quotes with logo, name, and role | items[].quote, items[].author_name, items[].author_role, items[].company_logo, autoplay |
| 7 | CTA Banner | Call-to-action section with heading, text, and button | headline, description, cta_text, cta_url, background_color, variant (centered/split) |
| 8 | Stats/Numbers | Animated counters for key metrics | items[].value, items[].label, items[].prefix, items[].suffix, animate_on_scroll |
| 9 | Logo Wall | Client/partner logo showcase | section_title, items[].logo_image, items[].alt_text, items[].link_url, rows |
| 10 | Accordion/FAQ | Expandable Q&A section | section_title, items[].question, items[].answer (rich_text), expand_first |
| 11 | Tab Content | Tabbed content panels | items[].tab_label, items[].content (rich_text), items[].image, default_tab |
| 12 | Image + Text | Side-by-side image and text block (left/right variants) | headline, body (rich_text), image, image_position (left/right), cta_text, cta_url |
| 13 | Video Embed | YouTube/Vimeo embed with optional overlay | video_url, poster_image, autoplay, title |
| 14 | Blog Listing | Filterable grid of blog posts | section_title, posts_per_page, filter_by_tag, show_pagination |
| 15 | Blog Article | Rich text article with table of contents | title, author, published_date, body (rich_text), featured_image, tags[], show_toc |
| 16 | Contact/Demo Form | HubSpot-integrated form section | headline, description, hubspot_form_id, success_message |
| 17 | Pricing Table | Tiered pricing comparison | items[].plan_name, items[].price, items[].currency, items[].features[], items[].cta_text, items[].cta_url, highlighted_plan |
| 18 | Navigation Header | Global header with logo, nav links, language switcher, CTA | logo_image, nav_items[].label, nav_items[].url, nav_items[].children[], cta_text, cta_url |
| 19 | Footer | Site footer with links, social icons, legal links | columns[].title, columns[].links[].label, columns[].links[].url, social_links[], copyright_text |
| 20 | Breadcrumb | Page location breadcrumb navigation | auto_generate (boolean), custom_items[].label, custom_items[].url |
| 21 | Related Content | Auto/manual related articles or case studies | mode (auto/manual), content_type (blog/case_study), manual_items[], max_items |
| 22 | Newsletter Signup | Email capture form | headline, description, hubspot_form_id, success_message, background_variant |
| 23 | Rich Text | General rich text content block | body (rich_text), max_width (narrow/default/wide) |
| 24 | Image Gallery | Lightbox-enabled image gallery | items[].image, items[].caption, items[].alt_text, columns (1/3/6), lightbox_enabled |
| 25 | Comparison Table | Feature comparison across plans/products | columns[].header, rows[].feature, rows[].values[], highlight_column |
| 26 | Timeline | Chronological event/milestone display | items[].date, items[].title, items[].description, items[].icon, orientation (vertical/horizontal) |
| 27 | Team/People | Team member cards with photo, name, role | items[].photo, items[].name, items[].role, items[].bio, items[].linkedin_url, columns |
| 28 | Social Proof | Integration badges, awards, certifications | section_title, items[].image, items[].label, items[].link_url, layout (grid/row) |
| 29 | Announcement Bar | Top-of-page dismissible notification bar | message, link_text, link_url, background_color, dismissible, show_on_pages[] |
| 30 | Custom HTML/Embed | Embed third-party scripts or custom HTML | html_content, sandbox (boolean), max_height |
| 31 | Competitor Comparison | Side-by-side comparison against competitors (SleekFlow, WATI, Respond.io) | section_title, items[].competitor_name, items[].competitor_logo, items[].features[], highlight_own, cta_text, cta_url |
| 32 | Event Calendar | Interactive calendar displaying upcoming events, webinars, and promotions | section_title, items[].event_title, items[].event_date, items[].event_description, items[].event_url, items[].event_type, display_mode (list/calendar) |
| 33 | Resource Download | Downloadable resources (whitepapers, guides, datasheets) with gated access | section_title, items[].title, items[].description, items[].file_url, items[].thumbnail, items[].file_type, hubspot_form_id, require_form |

### 10.2 Widget Configuration Schema

Each widget's configuration is defined in a JSON schema file. The CMS validates widget content against this schema on save and submit.

```yaml
# Example: widget-schemas/hero-banner.yaml
widget_id: hero_banner
display_name: "Hero Banner"
category: "Hero"
fields:
  headline:
    type: text
    max_length: 80
    required: true
    label: "Headline"
  subheadline:
    type: text
    max_length: 300
    required: false
    label: "Subheadline"
  cta_text:
    type: text
    max_length: 80
    required: true
    label: "CTA Button Text"
  cta_url:
    type: url
    required: true
    label: "CTA Button URL"
  background_image:
    type: image
    required: true
    label: "Background Image"
    recommended_dimensions: "1920x800"
  background_video_url:
    type: url
    required: false
    label: "Background Video URL"
  overlay_opacity:
    type: number
    min: 0
    max: 100
    default: 40
    label: "Overlay Opacity (%)"
```

### 10.3 Widget Ordering (Drag-and-Drop)

- Page structure is defined as an ordered list of widget instances in the `page_structure` JSON column on a page-level settings record.
- The editor displays widgets in order with drag handles on the left side of each widget.
- Drag-and-drop reordering updates the `page_structure` order array.
- Drop zones are highlighted during drag (`color-brand-primary-light` background, dashed border).
- Widget states during editing: default (neutral border), selected (blue outline `color-brand-primary`), hovered (dashed outline), error (red outline `color-error`).

### 10.4 Widget Preview in Editor

- The center panel of the page builder shows a live preview of widget content as the editor types.
- Preview updates are debounced (300ms delay) to avoid flicker.
- Preview renders using the same component library as the public website (shared design tokens).
- Editors can toggle between desktop, tablet, and mobile preview widths.

---

## 11. SEO Management

### 11.1 Per-Page, Per-Language SEO Fields

Every page in every language has the following CMS-managed SEO fields:

| Field | Type | Max Length | Required | Description |
|---|---|---|---|---|
| `meta_title` | text | 60 chars | Yes | HTML `<title>` tag content |
| `meta_description` | text | 155 chars | Yes | `<meta name="description">` content |
| `og_title` | text | 60 chars | No (falls back to meta_title) | `<meta property="og:title">` |
| `og_description` | text | 155 chars | No (falls back to meta_description) | `<meta property="og:description">` |
| `og_image` | image | N/A | Recommended | `<meta property="og:image">` — minimum 1200x630px |
| `canonical_url` | url | 2048 chars | Auto-generated | `<link rel="canonical">` — auto-set to page URL unless manually overridden |
| `robots` | text | 50 chars | No | `<meta name="robots">` — defaults to `index, follow` |
| `structured_data` | json | N/A | Auto-generated | JSON-LD structured data (editable override) |

### 11.2 Structured Data Output (JSON-LD)

The CMS auto-generates JSON-LD structured data based on page type:

| Page Type | Schema.org Type | Auto-Generated Fields |
|---|---|---|
| All pages (global) | `Organization` | name, url, logo, contactPoint, sameAs (social links) |
| All pages with breadcrumbs | `BreadcrumbList` | itemListElement (from page hierarchy) |
| Blog articles | `Article` / `BlogPosting` | headline, datePublished, dateModified, author, image, description |
| Case studies | `Article` | headline, datePublished, description, about |
| Pricing | `SoftwareApplication` | name, offers, operatingSystem |

Editors can override auto-generated structured data via the JSON editor in the SEO panel.

### 11.3 hreflang Tag Generation

The CMS auto-generates hreflang tags for every page based on the configured language matrix:

```html
<link rel="alternate" hreflang="en" href="https://omnichat.ai/en/{page}/">
<link rel="alternate" hreflang="zh-HK" href="https://omnichat.ai/zh-hk/{page}/">
<link rel="alternate" hreflang="zh-TW" href="https://omnichat.ai/zh-tw/{page}/">
<link rel="alternate" hreflang="zh-CN" href="https://omnichat.ai/zh-cn/{page}/">
<link rel="alternate" hreflang="en-HK" href="https://omnichat.ai/en-hk/{page}/">
<link rel="alternate" hreflang="en-SG" href="https://omnichat.ai/en-sea/{page}/">
<link rel="alternate" hreflang="ja" href="https://omnichat.ai/ja/{page}/">
<link rel="alternate" hreflang="x-default" href="https://omnichat.ai/en/{page}/">
```

**Rules:**
- hreflang tags are bidirectional (every page links to all language variants, and all variants link back).
- `x-default` always points to the `/en/` version.
- All `href` values are absolute URLs with HTTPS.
- Only languages with published content for that page are included in hreflang output. If zh-CN for a given page has no published content, the zh-CN hreflang tag is omitted for that page.

### 11.4 XML Sitemap Auto-Generation

- One sitemap index file: `https://omnichat.ai/sitemap.xml`
- Per-language sitemaps: `/sitemap-en.xml`, `/sitemap-zh-hk.xml`, `/sitemap-zh-tw.xml`, etc.
- Each sitemap entry includes hreflang annotations via `<xhtml:link>` elements.
- Sitemaps are regenerated automatically when content is published or unpublished.
- Sitemaps include `<lastmod>` based on `published_at` timestamps.
- `robots.txt` references the sitemap index: `Sitemap: https://omnichat.ai/sitemap.xml`.

### 11.5 SEO Completeness Dashboard

- The CMS dashboard shows a per-page, per-language SEO completeness indicator.
- Fields tracked: meta_title, meta_description, og_image, structured_data.
- Pages with missing required SEO fields are flagged with a warning icon.
- SEO fields are part of the overall "content completeness" metric shown in the language progress dashboard.

---

## 12. CMS UI/UX Requirements

### 12.1 Autosave

- Drafts auto-save every **30 seconds** after the last change (debounced — timer resets on each keystroke).
- Visual indicator in the page header: "Saving..." (during save) → "Saved at 14:32" (after save) → "Unsaved changes" (when dirty).
- Autosave only applies to `draft` status content. Content in `pending`, `approved`, or `published` status is not auto-saved.
- Navigating away with unsaved changes triggers a browser `beforeunload` confirmation dialog.

### 12.2 Character Counter

- Displayed below every text field that has a defined character limit.
- Format: `42 / 80 characters`.
- At **80% of limit** (e.g., 64/80): counter text turns amber (`color-warning`). This is a visual-only warning — input is not blocked.
- At **100% of limit** (e.g., 80/80): counter text turns red (`color-error`), input border turns red. Further input is allowed but "Submit for Review" is blocked.
- At **over limit** (e.g., 85/80): counter shows red with negative remaining: `85 / 80 characters (5 over)`. Submit is blocked.

### 12.3 Loading, Error, and Empty States

Per the design system (Section 11.9), every data-fetching view handles four states:

| State | UI Treatment |
|---|---|
| **Loading** | Skeleton placeholders matching the expected layout — not a spinner alone. Content areas show grey animated blocks. |
| **Success** | Full content rendered normally. |
| **Error** | Error message + description + "Retry" button. Example: "Failed to load content. Check your connection and try again." [Retry] |
| **Empty** | Relevant illustration + descriptive heading + explanation text + primary CTA. Example: illustration of an empty page → "No content yet" → "Start building this page by adding your first section." → [Add Section] |

### 12.4 Responsive Admin Layout

| Breakpoint | Layout |
|---|---|
| Desktop (1280px+) | Full sidebar (240px) + main content area. Content editor max-width: 960px for forms, 100% for tables. |
| Tablet (768px–1279px) | Collapsed sidebar (64px, icon-only) + full-width content. Sidebar expands on hover/click. |
| Mobile (<768px) | No sidebar — hamburger menu triggers full-width drawer. Content stacks vertically. |

Touch targets: minimum 44x44px on all interactive elements (WCAG 2.2 AA).

### 12.5 Keyboard Navigation (WCAG 2.2 AA)

- All interactive elements are keyboard-navigable via Tab, Shift+Tab, Enter, Escape, and Arrow keys.
- Focus ring: `2px solid color-brand-primary` + `2px offset` on all focused elements.
- Tab order follows visual reading order (left-to-right, top-to-bottom).
- Modals trap focus inside and return focus to the trigger element on close.
- Skip navigation link at the top of every page: "Skip to main content".
- Keyboard shortcuts for power users:
  - `Ctrl/Cmd + S` — Save draft
  - `Ctrl/Cmd + Shift + P` — Preview
  - `Ctrl/Cmd + Shift + S` — Submit for review
  - `Escape` — Close modal/drawer

### 12.6 Approval Board

The Approval Board is a dedicated view for reviewing content submissions:

**Columns:**
- Content key (`page.section.field`)
- Language
- Status (badge with colour per design system: draft=grey, pending=blue, approved=green, rejected=red, scheduled=amber)
- Submitted by (maker)
- Submitted at
- Reviewed by (checker, if applicable)
- Actions (Approve, Reject, View)

**Filters:**
- Status: All, Pending, Approved, Rejected, Scheduled
- Language: All, or specific language
- Page: All, or specific page
- Date range: From/To date pickers
- Submitted by: User selector

**Features:**
- Default sort: newest first (`submitted_at DESC`).
- Bulk selection via checkboxes with sticky bulk action bar at bottom.
- Bulk approve, bulk reject (requires shared comment), bulk publish.
- Real-time badge counts in sidebar navigation: "Approval Board (12)" showing pending items count.

### 12.7 Notification System

| Event | In-App Notification | Email (configurable) |
|---|---|---|
| Content submitted for review | Notified: all Admins and Super Admins with access to the content's language | Yes |
| Content approved | Notified: the submitter (maker) | Yes |
| Content rejected | Notified: the submitter (maker) — includes rejection comment | Yes |
| Content published | Notified: the submitter and approver | Yes |
| Scheduled content published (auto) | Notified: the user who scheduled it | Yes |
| Content flagged as stale | Notified: users assigned to the target language | No (in-app only) |
| User account created | Notified: the new user | Yes (welcome email with password reset link) |

In-app notifications appear as a bell icon in the top app bar with an unread count badge. Clicking opens a notification dropdown with the last 20 notifications. Mark as read on click. "View all" link to full notification history.

---

## 13. API Specification

### 13.1 Response Envelope

All API responses use a consistent envelope:

**Success response:**
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 142
  }
}
```

**Error response:**
```json
{
  "success": false,
  "error": {
    "code": "SELF_APPROVAL_NOT_ALLOWED",
    "message": "You cannot approve content that you submitted.",
    "details": {}
  }
}
```

### 13.2 Error Codes

| Code | HTTP Status | Description |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Request body fails schema validation |
| `INVALID_TRANSITION` | 400 | Workflow state transition not allowed |
| `CHARACTER_LIMIT_EXCEEDED` | 400 | Content field exceeds max character length |
| `UNAUTHENTICATED` | 401 | Missing or invalid JWT token |
| `TOKEN_EXPIRED` | 401 | JWT access token has expired |
| `FORBIDDEN` | 403 | User lacks required role or permission |
| `SELF_APPROVAL_NOT_ALLOWED` | 403 | Maker-checker violation |
| `LANGUAGE_ACCESS_DENIED` | 403 | User does not have access to requested language |
| `NOT_FOUND` | 404 | Requested resource does not exist |
| `CONTENT_LOCKED` | 409 | Content is being edited by another user |
| `MEDIA_IN_USE` | 409 | Cannot delete media with active references |
| `LAST_SUPER_ADMIN` | 409 | Cannot deactivate the last Super Admin |
| `ACCOUNT_LOCKED` | 429 | Too many failed login attempts |
| `RATE_LIMITED` | 429 | Rate limit exceeded |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

### 13.3 Complete Endpoint List

#### Authentication

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/auth/login` | No | Authenticate with email + password. Returns JWT in httpOnly cookie. |
| `POST` | `/api/auth/logout` | Yes | Invalidate current session. Clears cookies. |
| `POST` | `/api/auth/refresh` | Cookie | Refresh access token using refresh token cookie. |
| `POST` | `/api/auth/change-password` | Yes + re-auth | Change own password. Invalidates all other sessions. |
| `POST` | `/api/auth/forgot-password` | No | Send password reset email. |
| `POST` | `/api/auth/reset-password` | Token | Reset password using emailed token. |

#### Content CRUD

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/content/:pageId` | Yes | Get all content items for a page. Query params: `lang`, `status`, `section_id`. |
| `GET` | `/api/content/:pageId/:sectionId` | Yes | Get all content items for a section. Query param: `lang`. |
| `GET` | `/api/content/:pageId/:sectionId/:fieldId` | Yes | Get a single content item. Query param: `lang`. |
| `PUT` | `/api/content/:pageId/:sectionId/:fieldId` | Yes (any role) | Save draft value. Body: `{ lang, value, field_type }`. |
| `DELETE` | `/api/content/:pageId/:sectionId/:fieldId` | Yes (Admin+) | Delete a content item. Query param: `lang`. |

#### Content Workflow (Single Field)

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/submit` | Yes (any role) | Submit single field for review. Query param: `lang`. |
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/approve` | Yes (Admin+) | Approve single field. Query param: `lang`. |
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/reject` | Yes (Admin+) | Reject single field. Body: `{ lang, comment }`. Comment required. |
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/publish` | Yes (Admin+) | Publish single field. Query param: `lang`. |
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/schedule` | Yes (Admin+) | Schedule single field. Body: `{ lang, scheduled_at }`. |
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/cancel-schedule` | Yes (Admin+) | Cancel scheduled publish. Query param: `lang`. |
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/rollback` | Yes (Admin+) | Rollback to draft from published. Query param: `lang`. |

#### Content Workflow (Section Batch)

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/content/:pageId/:sectionId/submit` | Yes (any role) | Submit all draft fields in section. Query param: `lang`. |
| `POST` | `/api/content/:pageId/:sectionId/approve` | Yes (Admin+) | Approve all pending fields in section. Query param: `lang`. |
| `POST` | `/api/content/:pageId/:sectionId/reject` | Yes (Admin+) | Reject all pending fields in section. Body: `{ lang, comment }`. |
| `POST` | `/api/content/:pageId/:sectionId/publish` | Yes (Admin+) | Publish all approved fields in section. Query param: `lang`. |

#### Content Versioning

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/content/:pageId/:sectionId/:fieldId/versions` | Yes | List version history. Query params: `lang`, `page`, `per_page`. |
| `GET` | `/api/content/:pageId/:sectionId/:fieldId/versions/:versionId` | Yes | Get a specific version's value. |
| `POST` | `/api/content/:pageId/:sectionId/:fieldId/versions/:versionId/restore` | Yes (Admin+) | Restore a version as new draft. Query param: `lang`. |

#### Content Copy

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/content/:pageId/:sectionId/copy-from-en` | Yes (any role) | Copy all EN published values to target language as drafts. Query param: `target_lang`. |

#### Public Content Delivery API (No Auth)

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/public/content/:pageId/:sectionId/:lang` | No | Get published content for a section in a specific language. Cached. |
| `GET` | `/api/public/content/:pageId/:lang` | No | Get all published content for a page in a specific language. Cached. |
| `GET` | `/api/public/seo/:pageId/:lang` | No | Get SEO metadata for a page. Cached. |
| `GET` | `/api/public/sitemap/:lang` | No | Get XML sitemap for a language. Cached. |
| `GET` | `/api/public/sitemap` | No | Get sitemap index. Cached. |
| `GET` | `/api/public/languages` | No | Get list of configured languages with their status. Cached. |

#### Preview API

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/preview/token` | Yes | Generate a preview token for a page + language. Body: `{ page_id, lang }`. |
| `GET` | `/api/preview/content/:pageId/:lang` | Token | Get draft content for preview. Query param: `token`. |

#### Media API

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/media` | Yes | List media files. Query params: `type`, `tag`, `search`, `page`, `per_page`. |
| `GET` | `/api/media/:id` | Yes | Get single media file metadata. |
| `POST` | `/api/media/upload` | Yes (any role) | Upload a media file. Multipart form data: `file`, `alt_text`, `tags[]`. |
| `PUT` | `/api/media/:id` | Yes (any role) | Update media metadata (alt text, tags). |
| `DELETE` | `/api/media/:id` | Yes (Admin+) | Delete media file. Fails if active references exist. |

#### User Management API

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/users` | Yes (Super Admin) | List all users. Query params: `role`, `status`, `page`, `per_page`. |
| `GET` | `/api/users/:id` | Yes (Super Admin) | Get single user details. |
| `POST` | `/api/users` | Yes (Super Admin) | Create a new user. Body: `{ email, name, role, languages[], page_groups[] }`. |
| `PUT` | `/api/users/:id` | Yes (Super Admin) | Update user (role, permissions, name). |
| `POST` | `/api/users/:id/deactivate` | Yes (Super Admin) | Deactivate a user. |
| `POST` | `/api/users/:id/reactivate` | Yes (Super Admin) | Reactivate a deactivated user. |
| `POST` | `/api/users/:id/reset-password` | Yes (Super Admin) | Send password reset email to user. |
| `GET` | `/api/users/me` | Yes | Get current user's profile. |
| `PUT` | `/api/users/me` | Yes | Update own profile (name only — not role or permissions). |

#### Audit Log API

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/audit` | Yes (Admin+) | Query audit logs. Query params: `user_id`, `action`, `page_id`, `lang`, `date_from`, `date_to`, `cursor`, `per_page`. Cursor-based pagination. |
| `GET` | `/api/audit/export` | Yes (Admin+) | Export audit logs as CSV. Query params: `date_from`, `date_to`. Streamed response. |

#### Settings API

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/settings` | Yes (Super Admin) | Get all system settings. |
| `PUT` | `/api/settings` | Yes (Super Admin) | Update system settings. Body: `{ key, value }`. |
| `GET` | `/api/settings/languages` | Yes | Get configured languages (readable by all authenticated users). |
| `PUT` | `/api/settings/languages` | Yes (Super Admin) | Update language configuration. |

#### Health Check

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/health` | No | Health check. Returns `{ status: "healthy", db: true, redis: true, cdn: true }`. |

---

## 14. Audit Logging

### 14.1 Audit Log Entry Schema

Every auditable action generates an immutable log entry with the following fields:

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Unique entry identifier |
| `user_id` | UUID | The user who performed the action |
| `action` | VARCHAR(30) | Action code (see Action Catalogue below) |
| `page_id` | VARCHAR(50) | Affected page (if applicable) |
| `content_key` | VARCHAR(200) | Full content key: `page_id.section_id.field_id` (if applicable) |
| `lang` | VARCHAR(10) | Language of affected content (if applicable) |
| `item_label` | VARCHAR(200) | Human-readable label for the affected item |
| `detail` | TEXT | Additional context (e.g., rejection comment, schedule datetime) |
| `old_value` | TEXT | Previous value (for content changes) |
| `new_value` | TEXT | New value (for content changes) |
| `ip_address` | INET | Client IP address |
| `user_agent` | TEXT | Client user agent string |
| `created_at` | TIMESTAMPTZ | Timestamp of the action (server time, UTC) |

### 14.2 Action Catalogue

| Category | Action Code | Description |
|---|---|---|
| **Authentication** | `login` | Successful login |
| | `logout` | Logout |
| | `failed_login` | Failed login attempt |
| | `lockout` | Account locked after 5 failed attempts |
| | `password_changed` | User changed their password |
| | `password_reset` | Password reset via email link |
| **Content** | `content_created` | New content item created (first draft save) |
| | `content_updated` | Draft content edited (includes old/new values) |
| | `content_submitted` | Content submitted for review |
| | `content_approved` | Content approved by reviewer |
| | `content_rejected` | Content rejected (detail includes comment) |
| | `content_published` | Content published |
| | `content_scheduled` | Content scheduled for future publish |
| | `content_schedule_cancelled` | Scheduled publish cancelled |
| | `content_unpublished` | Content unpublished |
| | `content_rolled_back` | Content rolled back to draft from published |
| | `content_copied` | Content copied from source language to target |
| | `version_restored` | Historical version restored as draft |
| **Media** | `media_uploaded` | New media file uploaded |
| | `media_deleted` | Media file deleted |
| | `media_metadata_updated` | Media alt text or tags updated |
| **Users** | `user_created` | New user account created |
| | `user_edited` | User account modified (role, permissions) |
| | `user_deactivated` | User account deactivated |
| | `user_reactivated` | User account reactivated |
| **Settings** | `settings_changed` | System settings modified (detail includes key + old/new) |
| | `language_config_changed` | Language configuration modified |

### 14.3 Immutability

The audit log table is **append-only**. The application layer enforces:
- No `UPDATE` statements against `audit_logs`.
- No `DELETE` statements against `audit_logs`.
- The database application user has `INSERT` and `SELECT` only on `audit_logs` (no `UPDATE` or `DELETE` grants).

### 14.4 Retention Policy

| Period | Treatment |
|---|---|
| 0–2 years | Full detail retained (all fields including `user_id`, `ip_address`, `user_agent`) |
| 2+ years | Pseudonymise: replace `user_id` with a one-way hash, clear `ip_address` and `user_agent`. Retain action, content_key, timestamps, and values for compliance. |

**GDPR compliance:** Audit trails qualify for the legitimate business interest exemption (Article 6(1)(f)), but pseudonymisation after 2 years reduces risk and respects the data minimisation principle. No excessive PII beyond `user_id`, `ip_address`, and `user_agent` is stored.

### 14.5 CSV Export

- Available to Admin and Super Admin roles.
- Export filtered by date range (required), plus optional filters: user, action, page, language.
- Streamed response (not buffered in memory) to handle large exports.
- CSV includes all audit log fields.
- Filename format: `audit_log_YYYY-MM-DD_to_YYYY-MM-DD.csv`.

---

## 15. Security Requirements

### 15.1 Input Validation

- **Allowlist-based validation:** All inputs validated against defined schemas (field types, max lengths, allowed characters). Reject unknown fields.
- **Server-side enforcement:** Client-side validation is a UX convenience only. All validation rules are enforced at the API layer.
- **Schema validation library:** Use Zod (TypeScript-native) for request body validation.
- **Rich text sanitisation:** HTML content in `rich_text` fields is sanitised using an allowlist of safe tags: `h2`, `h3`, `h4`, `p`, `strong`, `em`, `a`, `ul`, `ol`, `li`, `blockquote`, `code`, `pre`, `img`, `table`, `thead`, `tbody`, `tr`, `th`, `td`. All other tags and attributes (e.g., `onclick`, `style`) are stripped. Use DOMPurify or similar.

### 15.2 SQL Injection Prevention

- **Parameterised queries exclusively.** Never concatenate user input into SQL strings.
- Use an ORM (Prisma, Knex, or TypeORM) that generates parameterised queries by default.
- Raw SQL queries (if any) must use parameterised placeholders (`$1`, `$2` for PostgreSQL).

### 15.3 HTTP Security Headers

| Header | Value | Purpose |
|---|---|---|
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' https://*.cdn.example.com; connect-src 'self'; frame-ancestors 'none'` | Prevent XSS and data injection |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` | Enforce HTTPS |
| `X-Content-Type-Options` | `nosniff` | Prevent MIME sniffing |
| `X-Frame-Options` | `DENY` | Prevent clickjacking (legacy fallback for CSP) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limit referrer information |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disable unused browser features |

### 15.4 Rate Limiting

| Endpoint Category | Limit | Window | Tracking Key |
|---|---|---|---|
| Authentication (`/api/auth/*`) | 10 requests | Per second | Per IP |
| Content write operations | 30 requests | Per second | Per user |
| Content read operations | 100 requests | Per second | Per user |
| Public API | 100 requests | Per second | Per IP |
| Media upload | 5 requests | Per minute | Per user |

Rate limiting is implemented at the application layer using Redis-backed sliding window counters. Exceeded limits return `429 Too Many Requests` with `Retry-After` header.

### 15.5 Dependency Security

- Pin all dependency versions. Use `package-lock.json` (npm) or `pnpm-lock.yaml`.
- Run `npm audit` (or Snyk/Trivy) in CI on every build. Block merges on critical/high severity CVEs.
- Subscribe to security advisories for all direct dependencies.
- Audit transitive dependencies — minimise the dependency tree.

### 15.6 Transport Security

- HTTPS enforced everywhere. TLS 1.2+ (prefer TLS 1.3).
- HSTS header with preload.
- No mixed content (all resources loaded over HTTPS).
- Certificate monitoring: alert on expiry within 30 days.

### 15.7 CORS

- Strict origin allowlisting. Only the CMS admin domain and the public website domain are permitted.
- `Access-Control-Allow-Credentials: true` only for the CMS admin origin.
- No wildcard (`*`) origins in production.

### 15.8 CSRF Protection

- Primary defence: `SameSite=Strict` cookies prevent cross-origin cookie transmission.
- Secondary defence: CSRF token in a custom header (`X-CSRF-Token`) for state-changing requests, validated against a server-side token.

---

## 16. Performance Requirements

### 16.1 API Response Times

| Metric | Target | Measurement |
|---|---|---|
| Content Delivery API (public) | p95 < 200ms | Measured at CDN edge (cache miss path) |
| Content Delivery API (cache hit) | p95 < 50ms | Measured at CDN edge |
| Admin API (content CRUD) | p95 < 500ms | Measured at application server |
| Admin API (workflow actions) | p95 < 300ms | Measured at application server |
| Media upload (10 MB file) | < 5 seconds end-to-end | Includes upload, validation, and metadata storage (variant generation is async) |
| Audit log query (1 year range, paginated) | p95 < 500ms | Cursor-based pagination |
| Preview API | p95 < 300ms | No caching |

### 16.2 CDN Performance

| Metric | Target |
|---|---|
| CDN cache hit ratio (public API) | > 95% |
| CDN cache hit ratio (media assets) | > 99% |
| CDN edge latency (Hong Kong) | p95 < 50ms |
| CDN edge latency (global) | p95 < 150ms |

### 16.3 Database Performance

| Metric | Target |
|---|---|
| Query p95 (indexed queries) | < 50ms |
| Query p95 (complex joins/aggregations) | < 200ms |
| Connection pool size (PgBouncer) | 20 per application instance |
| Max active connections to PostgreSQL | 100 |

### 16.4 CMS Admin UI Performance

| Metric | Target |
|---|---|
| Initial page load (SPA) | < 2 seconds |
| Route navigation (in-app) | < 500ms |
| Language switching in editor | < 1 second |
| Autosave round-trip | < 1 second |
| JS bundle size (gzipped) | < 200KB |

### 16.5 Connection Pooling

- **PgBouncer** deployed between the application and PostgreSQL in transaction pooling mode.
- Prevents connection exhaustion under load.
- Each application instance maintains 20 connections in the pool.
- Idle connection timeout: 60 seconds.
- Max client connections to PgBouncer: 500.

---

## 17. Database Schema

### 17.1 Full SQL Schema

```sql
-- ============================================================
-- Users
-- ============================================================
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    name            VARCHAR(100) NOT NULL,
    password_hash   TEXT NOT NULL,
    role            VARCHAR(20) NOT NULL DEFAULT 'normal_user'
                    CHECK (role IN ('super_admin', 'admin', 'normal_user')),
    status          VARCHAR(20) NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'deactivated')),
    languages       JSONB NOT NULL DEFAULT '[]'::jsonb,
    page_groups     JSONB NOT NULL DEFAULT '[]'::jsonb,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_status ON users(status);

-- ============================================================
-- Content Items
-- ============================================================
CREATE TABLE content_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_id         VARCHAR(50) NOT NULL,
    section_id      VARCHAR(50) NOT NULL,
    field_id        VARCHAR(50) NOT NULL,
    lang            VARCHAR(10) NOT NULL,
    field_type      VARCHAR(20) NOT NULL
                    CHECK (field_type IN ('text', 'rich_text', 'image', 'url', 'number', 'boolean', 'json')),
    draft           TEXT,
    published       TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft'
                    CHECK (status IN ('draft', 'pending', 'approved', 'rejected', 'published', 'scheduled')),
    version         INTEGER NOT NULL DEFAULT 0,
    maker_id        UUID REFERENCES users(id),
    checker_id      UUID REFERENCES users(id),
    checker_comment TEXT,
    submitted_at    TIMESTAMPTZ,
    reviewed_at     TIMESTAMPTZ,
    published_at    TIMESTAMPTZ,
    scheduled_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    UNIQUE(page_id, section_id, field_id, lang),

    -- Maker-checker constraint: submitter cannot be their own approver
    CHECK (maker_id IS DISTINCT FROM checker_id OR checker_id IS NULL)
);

CREATE INDEX idx_content_status ON content_items(status);
CREATE INDEX idx_content_page_lang ON content_items(page_id, lang);
CREATE INDEX idx_content_page_section_lang ON content_items(page_id, section_id, lang);
CREATE INDEX idx_content_maker ON content_items(maker_id);
CREATE INDEX idx_content_scheduled ON content_items(scheduled_at) WHERE scheduled_at IS NOT NULL;

-- ============================================================
-- Content Versions (append-only)
-- ============================================================
CREATE TABLE content_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id) ON DELETE CASCADE,
    version         INTEGER NOT NULL,
    value           TEXT NOT NULL,
    published_by    UUID NOT NULL REFERENCES users(id),
    published_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    UNIQUE(content_item_id, version)
);

CREATE INDEX idx_versions_content_item ON content_versions(content_item_id, version DESC);

-- ============================================================
-- Media
-- ============================================================
CREATE TABLE media (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    original_filename VARCHAR(255) NOT NULL,
    stored_filename VARCHAR(255) NOT NULL UNIQUE,
    mime_type       VARCHAR(100) NOT NULL,
    file_size       INTEGER NOT NULL,
    width           INTEGER,
    height          INTEGER,
    alt_text        VARCHAR(255) NOT NULL,
    tags            JSONB NOT NULL DEFAULT '[]'::jsonb,
    cdn_url_original    TEXT NOT NULL,
    cdn_url_medium      TEXT,
    cdn_url_thumbnail   TEXT,
    cdn_url_webp        TEXT,
    cdn_url_avif        TEXT,
    used_in         JSONB NOT NULL DEFAULT '[]'::jsonb,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_media_mime ON media(mime_type);
CREATE INDEX idx_media_uploaded_by ON media(uploaded_by);
CREATE INDEX idx_media_tags ON media USING GIN(tags);

-- ============================================================
-- Audit Logs (append-only, immutable)
-- ============================================================
CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(30) NOT NULL,
    page_id         VARCHAR(50),
    content_key     VARCHAR(200),
    lang            VARCHAR(10),
    item_label      VARCHAR(200),
    detail          TEXT,
    old_value       TEXT,
    new_value       TEXT,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Audit log indexes optimised for common query patterns
CREATE INDEX idx_audit_created ON audit_logs(created_at DESC);
CREATE INDEX idx_audit_user ON audit_logs(user_id, created_at DESC);
CREATE INDEX idx_audit_action ON audit_logs(action, created_at DESC);
CREATE INDEX idx_audit_page ON audit_logs(page_id, created_at DESC);
CREATE INDEX idx_audit_lang ON audit_logs(lang, created_at DESC);

-- ============================================================
-- Scheduled Actions
-- ============================================================
CREATE TABLE scheduled_actions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_item_id UUID NOT NULL REFERENCES content_items(id) ON DELETE CASCADE,
    action_type     VARCHAR(20) NOT NULL
                    CHECK (action_type IN ('publish', 'unpublish')),
    scheduled_at    TIMESTAMPTZ NOT NULL,
    scheduled_by    UUID NOT NULL REFERENCES users(id),
    executed        BOOLEAN NOT NULL DEFAULT false,
    executed_at     TIMESTAMPTZ,
    failed          BOOLEAN NOT NULL DEFAULT false,
    failure_reason  TEXT,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_scheduled_pending ON scheduled_actions(scheduled_at)
    WHERE executed = false AND failed = false;

-- ============================================================
-- Settings
-- ============================================================
CREATE TABLE settings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    key             VARCHAR(100) NOT NULL UNIQUE,
    value           JSONB NOT NULL,
    updated_by      UUID REFERENCES users(id),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Pre-populate default settings
INSERT INTO settings (key, value) VALUES
    ('languages', '[
        {"code": "en", "label": "English (Global)", "region": "Global", "url_prefix": "/en/", "enabled": true, "default": true},
        {"code": "zh-hk", "label": "繁體中文 (香港)", "region": "Hong Kong", "url_prefix": "/zh-hk/", "enabled": true, "default": false},
        {"code": "zh-tw", "label": "繁體中文 (台灣)", "region": "Taiwan", "url_prefix": "/zh-tw/", "enabled": true, "default": false},
        {"code": "zh-cn", "label": "简体中文", "region": "Mainland China", "url_prefix": "/zh-cn/", "enabled": true, "default": false},
        {"code": "en-hk", "label": "English (Hong Kong)", "region": "Hong Kong", "url_prefix": "/en-hk/", "enabled": true, "default": false},
        {"code": "en-sea", "label": "English (SEA)", "region": "Southeast Asia", "url_prefix": "/en-sea/", "enabled": true, "default": false},
        {"code": "ja", "label": "日本語", "region": "Japan", "url_prefix": "/ja/", "enabled": true, "default": false}
    ]'::jsonb),
    ('site_name', '"Omnichat"'::jsonb),
    ('default_timezone', '"Asia/Hong_Kong"'::jsonb),
    ('session_timeout_minutes', '60'::jsonb),
    ('autosave_interval_seconds', '30'::jsonb),
    ('max_versions_retained', '10'::jsonb);
```

### 17.2 Key Constraints Summary

| Constraint | Table | Type | Description |
|---|---|---|---|
| Unique content per field/lang | `content_items` | `UNIQUE` | `(page_id, section_id, field_id, lang)` — one item per field per language |
| Maker ≠ Checker | `content_items` | `CHECK` | `maker_id IS DISTINCT FROM checker_id OR checker_id IS NULL` |
| Valid status values | `content_items` | `CHECK` | Status must be one of 6 valid values |
| Valid field types | `content_items` | `CHECK` | Field type must be one of 7 valid values |
| Valid roles | `users` | `CHECK` | Role must be `super_admin`, `admin`, or `normal_user` |
| Valid user status | `users` | `CHECK` | Status must be `active` or `deactivated` |
| Unique version per item | `content_versions` | `UNIQUE` | `(content_item_id, version)` |
| Unique setting keys | `settings` | `UNIQUE` | `(key)` |
| Unique stored filename | `media` | `UNIQUE` | `(stored_filename)` — UUID-based, collision-proof |
| Referential integrity | All FK columns | `FOREIGN KEY` | Enforced at database level |

### 17.3 Index Strategy

| Index | Purpose | Query Pattern |
|---|---|---|
| `idx_content_page_section_lang` | Content editing: load all fields for a section | `WHERE page_id = ? AND section_id = ? AND lang = ?` |
| `idx_content_status` | Approval board: filter by status | `WHERE status = 'pending'` |
| `idx_content_scheduled` | Scheduler worker: find due items | `WHERE scheduled_at <= NOW()` (partial index) |
| `idx_audit_created` | Audit log: default sort by recency | `ORDER BY created_at DESC` |
| `idx_audit_user` | Audit log: filter by user | `WHERE user_id = ? ORDER BY created_at DESC` |
| `idx_media_tags` | Media library: filter by tag | GIN index for JSONB array containment queries |
| `idx_versions_content_item` | Version history: get versions for an item | `WHERE content_item_id = ? ORDER BY version DESC` |

---

*End of Document — Omnichat CMS Functional Specification v1.0*
*Document Version: 1.0 | Last Updated: 2026-03-17 | Prepared by: GreenTomato*
