<!-- last-updated: 2026-03-20 -->
# Omnichat Project Specification

**Version:** 2.0
**Last Updated:** 2026-03-17
**Prepared by:** GreenTomato
**Status:** Draft

---

## 1. Project Overview

### 1.1 Client & Project Summary

| Field | Detail |
|---|---|
| **Client** | Omnichat |
| **Project Type** | Rebranding + Website Revamp + CMS Development |
| **Existing Domains** | omnichat.ai, blog.omnichat.ai |
| **Primary Geographies** | Hong Kong, Taiwan, Singapore, Malaysia, Thailand, China (WeChat), Japan |
| **Target Company Size** | 50-2,000 employees; mid-market to enterprise (above $5M USD annual revenue) |
| **Key Verticals** | Retail & Fashion, Beauty & Wellness, Automotive, Travel & Hospitality |

This specification outlines the deliverables, functional requirements, and technical details for the Omnichat rebranding and website revamp project. It serves as the authoritative reference for all design, development, and QA activities.

### 1.2 Strategic Context

The project repositions Omnichat from "omnichannel messaging tool" to "revenue infrastructure" -- the platform that closes the loop between social ad spend and attributable sales. The website revamp is built around three strategic pillars:

1. **Revenue-First Positioning** -- Shift the brand narrative to emphasise attributable, repeatable revenue from messaging channels.
2. **Social-to-Sale Architecture** -- Design the site around the complete FB/IG to Chat to Purchase to Repeat loop, mapping every feature page to a step in the buyer's revenue journey.
3. **Asia-Native Intelligence** -- 7 native channels across 7 markets. First-party conversational data across WhatsApp, LINE, WeChat, Instagram, Facebook, TikTok, and Live Chat.

### 1.3 Objectives

| # | Objective | Measure |
|---|---|---|
| 1 | Establish Omnichat as revenue infrastructure, not a messaging tool | Brand perception audit post-launch; positioning language adopted by sales team |
| 2 | Increase demo request conversion rate | Baseline vs. post-launch demo form submissions (tracked via GA4 + HubSpot) |
| 3 | Elevate industry verticals as first-class SEO and conversion surfaces | Organic traffic to industry pages; industry page to demo conversion rate |
| 4 | Consolidate fragmented pricing experience | Single pricing page completion rate; reduction in support tickets about pricing |
| 5 | Achieve Core Web Vitals "Good" rating across all pages | LCP <2.5s, INP <200ms, CLS <0.1, TTFB <800ms |
| 6 | Support 7 language/region variants with independent content per market | CMS content completeness per language; hreflang validation |

### 1.4 Success Metrics

- **Performance:** All pages pass Core Web Vitals assessment on mobile, tablet, and desktop (Google PageSpeed Insights).
- **SEO:** 100% of pages have valid hreflang, canonical, structured data, and Open Graph tags. XML sitemaps auto-generated per language variant.
- **Accessibility:** WCAG 2.2 Level AA compliance on all public-facing pages (per design-system.md Section 7).
- **CMS:** Content editors can create, read, update, delete, preview, schedule, and publish content across all 7 language variants without developer intervention.
- **Uptime:** 99.9% availability post-launch (measured monthly, excluding scheduled maintenance).

### 1.5 Target Audience (Buyer ICP)

The website must address a three-person buying committee:

| Role | Title | Primary Concern |
|---|---|---|
| **Champion** | Head of Digital / E-Commerce / CRM | Technical proof, integrations, day-to-day evaluation |
| **Economic Buyer** | CMO / VP Marketing | ROI, revenue attribution, competitive positioning |
| **Technical Evaluator** | IT / Engineering Lead | Architecture, security, API capability, data compliance |

---

## 2. Rebranding Services

### 2.1 Market Research & Consultation

- Conduct competitive landscape analysis across the omnichannel messaging/chat industry.
- Stakeholder interviews and brand perception audit.
- Deliver a research findings report with strategic recommendations.
- Benchmark against key competitors: SleekFlow, WATI, Respond.io.

### 2.2 Brand Identity Development

| Deliverable | Details |
|---|---|
| Logo Refresh | Updated logo with colour refinement; provide formats: PNG, AI |
| Colour Palette | Primary, secondary, and accent colours with HEX, RGB, and CMYK values |
| Typography | Primary and secondary typefaces for headings, body, and UI elements |
| Iconography | Icon style guide and base icon set |

### 2.3 Brand Identity Guideline Document

- Minimum 8 pages covering:
  - Logo usage rules (clear space, minimum size, do's and don'ts)
  - Colour palette specifications
  - Typography hierarchy and usage
  - Visual system (photography style, illustration style, graphic elements)

### 2.4 Design Token Integration

Per the Omnichat Design System (design-system.md Section 2), all brand identity decisions must be formalised as design tokens -- the single source of truth consumed by all platforms. Once the Brand Identity Guideline is finalised, the following tokens must be populated:

| Token Category | Tokens to Define | Source |
|---|---|---|
| **Brand Colours** | `color-brand-primary`, `color-brand-primary-dark`, `color-brand-primary-light`, `color-brand-secondary`, `color-brand-secondary-dark` | Brand Identity Guideline colour palette |
| **Typography** | Heading/Display typeface, Body/UI typeface, CJK typefaces (Noto Sans TC/SC) | Brand Identity Guideline typography |
| **Semantic Colours** | Success, Warning, Error, Info (and light variants) | Design system defaults unless overridden |
| **Dark Mode Layer** | Surface, text, and border token mappings for `[data-theme="dark"]` | Derived from brand colours |

Design tokens are maintained in a single source file (`tokens.json` in Style Dictionary format) and compiled to:
- CSS custom properties (`--oc-color-brand-primary`) for the website
- SCSS variables for build-time usage
- JSON for the CMS admin theme

### 2.5 Brand Application to Digital

The Brand Identity Guideline must include a digital application section covering:
- Button styles mapped to design system button variants (Primary, Secondary, Ghost, Destructive)
- Colour usage in UI contexts: CTAs, active states, links, hover states, disabled states
- Typography hierarchy as applied to web headings (H1-H6), body copy, labels, and micro text
- Icon usage rules per design-system.md Section 5 (Lucide Icons as primary library, brand custom icons as SVGs)
- Motion principles: purposeful animation aligned with design system duration and easing tokens

---

## 3. Information Architecture & UX Design

### 3.1 Information Architecture

#### Current Site IA (omnichat.ai -- as indexed by Google)

The live site uses 5 top-level nav sections. Key observations from the full sitemap (1,000+ indexed URLs, sourced via Yoast SEO sitemap):

| Nav Section | What's Inside | Issues Identified |
|---|---|---|
| **Platforms** | 7 channels (WhatsApp, FB Messenger, Instagram, LINE, WeChat, TikTok, Live Chat) + 3 integrations (Salesforce, HubSpot, Emarsys) | "Platforms" and "Products" create overlapping mental models -- buyers confuse channels with outcomes |
| **Products** | Solutions (Customer Service, Marketing, OMO Sales, Social CDP) + 15+ Feature pages + 8 Industry verticals | Overloaded section; industries are buried as a sub-category despite being strong conversion drivers |
| **Customers** | 160+ success stories filterable by industry (`/clients/type/`) and feature (`/clients/features/`) | Excellent content depth, but discovery is weak -- no dedicated industry landing pages to capture SEO |
| **Resources** | Blog, E-books, Events/Webinars | Thin top-level presence; no newsletter capture entry point |
| **Company** | About, Partner Program, Media Centre | Fine as-is |

**Additional findings from sitemap not surfaced in nav:**
- **Pricing is hidden and fragmented**: 4 separate quote-request pages exist (`/pricing/`, `/cdp-pricing/`, `/omo-pricing/`, `/online-chat-commerce-pricing/`) but none are linked from the main navigation -- users have no discoverable path to pricing information
- **SEO competitor pages** exist but are hidden: `/sleekflow-alternative/`, `/wati-alternative/`, `/respond-io-alternative/`
- **Event landing pages** are siloed with no consistent URL pattern or nav linkage
- **7 language/region variants** in use: root (EN), `/hk/`, `/zh-hk/`, `/tw/`, `/sg/`, `/sc/`, `/en/`, `/jp/` (Japanese)

---

#### Design Rationale for Proposed IA

The revamp restructures around three visitor intents rather than product taxonomy:

1. **"What problem does it solve?"** --> Solutions
2. **"Which channels / integrations does it support?"** --> Platform
3. **"Proof it works for businesses like mine"** --> Industries + Customers

This reduces cognitive load, elevates Industries to a first-class SEO and conversion surface, and consolidates the fragmented pricing experience into one page.

---

#### Proposed Sitemap (up to 33 pages)

```
HOME (1)

SOLUTIONS (5 pages)                    -- by business outcome
+-- Customer Service
+-- Marketing & Engagement
+-- OMO (Online-Merge-Offline) Sales
+-- Social CDP
+-- [Solutions Overview / listing]

PLATFORM (8 pages)                     -- by channel + integrations
+-- Platform Overview
+-- WhatsApp Business API
+-- Facebook Messenger
+-- Instagram
+-- LINE
+-- WeChat & TikTok
+-- Website Live Chat
+-- Integrations (Salesforce, HubSpot, Emarsys)

FEATURES (5 pages)                     -- flagship capability deep-dives
+-- Omni AI
+-- Broadcast & Campaigns
+-- Customer Journey Builder
+-- WhatsApp Commerce (Catalog, Payment, Flows, Loyalty CRM)
+-- Analytics & Sales Performance

INDUSTRIES (4 pages)                   -- social proof by vertical
+-- Retail & Fashion
+-- Beauty & Cosmetics
+-- Automotive & Real Estate
+-- Travel, Hospitality & Education

CUSTOMERS (3 pages)
+-- Case Studies (listing -- filterable by industry, channel, feature)
+-- Case Study Detail (template, counted as 1 unique template)
+-- Testimonials / Wall of Love

RESOURCES (3 pages)
+-- Blog (listing)
+-- Blog Article (template)
+-- E-books & Events

PRICING (1 page)

COMPANY (3 pages)
+-- About Us
+-- Partner Program
+-- Media Centre / Press

UTILITY (3 pages)
+-- Book a Demo (dedicated landing page)
+-- Contact Us
+-- Legal (Privacy Policy, Terms of Service -- tabbed or separate)
```

**Total: 33 page types / templates** (individual case study articles counted as one reusable template)

---

#### Navigation Structure

| Level | Items |
|---|---|
| Primary nav | Solutions . Platform . Features . Industries . Customers . Resources . Pricing |
| Secondary nav (Company) | About . Partners . Media Centre |
| Header CTAs | Book a Demo (primary) . Free Trial (secondary) . Login (utility) |
| Language switcher | Persistent in header |
| Footer nav | All primary nav items + Company + Legal + Social links |

---

#### Key User Flows

| Journey | Entry | Path | Conversion |
|---|---|---|---|
| Outcome-first buyer | Homepage | Solutions --> Solution detail --> Demo CTA | Book a Demo |
| Channel-first buyer | Homepage | Platform --> Channel page --> Features --> Demo CTA | Book a Demo |
| Industry validation | Blog / Search | Industry page --> Case Studies --> Demo CTA | Book a Demo |
| Self-serve explorer | Paid ad / SEO | Features --> Pricing --> Free Trial | Free Trial |
| Research / education | Organic search | Blog article --> E-book --> Newsletter signup | Lead capture |

---

#### IA Improvements vs. Current Site

| Area | Current (Live Site) | Proposed |
|---|---|---|
| Top-level nav | Platforms . Products . Customers . Resources . Company | Solutions . Platform . Features . Industries . Customers . Resources . Pricing |
| "Products" section | Overloaded: Solutions + Features + Industries mixed | Split into 3 distinct sections with clear intent |
| Industries | Buried under Products dropdown (no dedicated pages) | Top-level nav + 4 dedicated landing pages (SEO + conversion) |
| Pricing | 4 separate quote-request pages, none linked in navigation -- completely hidden from users | Single "Plans & Pricing" page in primary nav: shows plan tiers and feature comparison, with Quote / Demo CTAs |
| Case Studies | 160+ stories with `/clients/type/` + `/clients/features/` filters | Filterable listing (by industry, channel, feature) + enriched detail template |
| Demo CTA | Button in header only | Dedicated `/book-a-demo/` landing page for campaign attribution |
| Resources | Blog + E-books + Events (minimal discovery) | Blog + E-books + Events with newsletter lead capture |
| Competitor/SEO pages | Hidden, no nav linkage (`/sleekflow-alternative/` etc.) | Preserved as SEO-only pages, not in primary nav |

---

#### Sitemap Deliverable

- Visual sitemap document (PDF / Figma) covering all 33 pages with URL slugs per language version
- User flow diagrams (Figma) for the 5 key journeys above

### 3.2 Wireframes & UI Design

#### Wireframe Requirements

- Low-fidelity wireframes for all unique page templates (33 templates).
- Wireframes must demonstrate content hierarchy, widget placement, and CTA positioning.
- Wireframes reviewed and signed off before proceeding to high-fidelity design.

#### High-Fidelity UI Design

- Pixel-perfect UI designs for all page templates.
- Designs must use the finalised design tokens from the Omnichat Design System.
- All components must follow the Atomic Design methodology (Brad Frost): Atoms --> Molecules --> Organisms --> Templates --> Pages (per design-system.md Section 8).

#### Responsive Breakpoints

Per design-system.md Section 3.1, designs must be produced at three master breakpoints with awareness of the full breakpoint scale:

| Breakpoint | Design Master Width | Grid Columns | Column Gutter | Outer Margin |
|---|---|---|---|---|
| **Mobile** | 375px | 1 | 16px | 16px |
| **Tablet** | 768px | 3 | 20px | 32px |
| **Desktop** | 1440px (design), 1920px (max) | 6 | 24px | 80px |

**Full breakpoint scale** (for development):

| Name | Min Width | Max Width | Target Devices |
|---|---|---|---|
| `xs` (Mobile S) | 320px | 374px | Small mobile |
| `sm` (Mobile) | 375px | 767px | Standard mobile |
| `md` (Tablet) | 768px | 1023px | Tablet portrait |
| `lg` (Tablet L / Small desktop) | 1024px | 1279px | Tablet landscape, small laptop |
| `xl` (Desktop) | 1280px | 1439px | Standard desktop |
| `2xl` (Wide Desktop) | 1440px | 1919px | Design target |
| `3xl` (Ultra Wide) | 1920px | -- | Max capped at 1920px |

**Container widths:**

| Name | Max Width | Usage |
|---|---|---|
| `container-narrow` | 768px | Blog articles, legal pages |
| `container-default` | 1280px | Standard page content |
| `container-wide` | 1440px | Full-bleed sections with inner padding |
| `container-full` | 100% | True full-bleed (hero backgrounds) |

#### Design Deliverables

- All designs delivered in Figma (or agreed design tool).
- Component library in Figma following the design system file structure (design-system.md Section 13.1).
- Design handoff includes spacing annotations, token references, and interaction states for all interactive components.

### 3.3 User Research Methodology

GreenTomato applies the **Nielsen Norman Group (NNG)** research framework for discovery -- grounding all design and product decisions in evidence from real users and stakeholders, not assumptions.

For the Omnichat project, the recommended discovery approach is **Option 2 -- Standard Discovery (11 Days)**, based on the following assessment:

| Factor | Assessment |
|---|---|
| Project complexity | Moderate -- existing website with 7 language variants, multiple user types |
| Existing system | Live site with real users and traffic data |
| Risk level | Medium -- revenue-critical marketing site but not mission-critical infrastructure |
| Client's user knowledge | Strong domain expertise but limited formal UX research |
| Timeline | 17-week delivery plan; discovery must be proportionate |

**Discovery activities:**

| Day | Activity | NNG Method |
|---|---|---|
| 1 | Stakeholder interviews (2-3 sessions) -- business, product, tech | Stakeholder Research |
| 2 | User interviews (2-3 sessions x 60 min) -- primary user segments | Qualitative User Research |
| 3-4 | Heuristic evaluation of existing site against NNG's 10 Usability Heuristics | Expert Review |
| 5-6 | Competitive benchmarking -- 3 competitors (SleekFlow, WATI, Respond.io) | Comparative Analysis |
| 7 | Synthesis -- affinity diagramming, pattern identification, insight clustering | Affinity Mapping |
| 8-9 | Current-state journey mapping for 2 primary user types | Experience Mapping |
| 10 | Report writing, persona drafting | Deliverable Production |
| 11 | Presentation to stakeholders | Deliverable Presentation |

**Discovery deliverables:**
- Discovery findings report with evidence-backed insights
- 2-3 user personas (aligned to the buyer ICP in Section 1.5)
- Current-state journey maps (per persona)
- Heuristic evaluation report with severity ratings
- Competitive benchmark matrix
- Prioritised opportunity areas

### 3.4 Multilingual Support

#### Language Versions

| # | Language | Region/Market | URL Structure | Status |
|---|---|---|---|---|
| 1 | Traditional Chinese | Hong Kong | /zh-hk/ | In scope |
| 2 | Traditional Chinese | Taiwan | /zh-tw/ | In scope |
| 3 | Simplified Chinese | Mainland China / General | /zh-cn/ | In scope |
| 4 | English | Hong Kong | /en-hk/ | In scope |
| 5 | English | Southeast Asia | /en-sea/ | In scope |
| 6 | English | Global | /en/ (default) | In scope |
| 7 | Japanese | Japan | /ja/ | Optional -- see Section 7.1 |

#### Multilingual Requirements

- hreflang tags for SEO across all language/region variants (including `x-default`).
- Language switcher component in the header/navigation -- architecture designed to scale for future language additions.
- RTL support: Not required (all languages are LTR).
- Content may vary per region (not just translation), managed via CMS.
- CMS supports per-language content independence (not just field-level translation).
- CJK typography overrides applied via `lang` attribute selectors (per design-system.md Section 4.4):
  - Chinese line height: increase by 0.1-0.15 above Latin equivalents
  - Font weight in Chinese: use 400 or 500 for body; 700 for headings -- avoid 300
  - Never use `text-transform: uppercase` on CJK content
- Date/number formatting matches locale (e.g., DD/MM/YYYY for HK).
- Per-language font stacks configured: `Noto Sans TC` for Traditional Chinese, `Noto Sans SC` for Simplified Chinese.

### 3.5 Page Scope

- Up to **33 pages** designed and developed.
- Each page built as a composition of CMS-managed widgets/blocks.
- Page templates to be defined during IA phase; estimated templates:
  - Homepage
  - Solutions (listing + detail)
  - Features (listing + detail)
  - Case Studies (listing + detail)
  - Blog (listing + article)
  - Contact / Demo Request
  - General content page

### 3.6 Technical Integration

#### HubSpot Integration

- Demo request forms embedded via HubSpot Forms API or embed code.
- Form submissions synced to HubSpot CRM as contacts/leads.
- UTM parameter pass-through for campaign attribution.
- Thank-you page or inline confirmation upon submission.
- HubSpot forms styled to match design system tokens (per design-system.md Section 9.4).
- Inline validation: on blur (not on keystroke) -- per NNG research.
- Submit button: keep enabled at all times -- validate on submit and scroll to first error with focus.

#### Google Analytics 4 (GA4)

- GA4 property setup and configuration.
- Event tracking implementation:
  - Page views (all pages, all language versions)
  - Form submissions (demo request, newsletter signup)
  - CTA clicks (key buttons and links)
  - Scroll depth
  - File downloads (if applicable)
- Cross-domain tracking between omnichat.ai and blog.omnichat.ai (if domains remain separate during transition).
- Google Tag Manager (GTM) implementation recommended for tag management.

---

## 4. Technical Architecture & Stack

### 4.1 Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend Framework** | Next.js (React) with SSR/SSG | SEO performance via server-side rendering; static generation for content pages; React ecosystem for component library |
| **Backend Runtime** | Node.js | Unified JavaScript stack; strong ecosystem for API development; aligns with Next.js server-side capabilities |
| **Database** | PostgreSQL | Robust relational database; JSONB support for flexible content modelling; mature ecosystem for migrations and tooling |
| **CMS** | Headless CMS (custom-built) | Decoupled architecture; API-driven content delivery; full control over content modelling, RBAC, and workflow |
| **Hosting / Deployment** | Vercel (frontend) / AWS (backend + database) | Vercel optimised for Next.js; AWS for database, media storage, and backend services |
| **CDN** | Vercel Edge Network / CloudFront | Global edge delivery; target >95% cache hit rate for static assets |
| **Search** | Algolia or Meilisearch | Instant site search across all content types and language variants |
| **Email / Notifications** | SendGrid or AWS SES | Transactional emails for CMS workflow notifications |

### 4.2 Architecture Overview

The system follows a **decoupled (headless) architecture** with strict separation between the CMS backend and the public-facing website.

```
                    +------------------+
                    |    CDN / Edge    |
                    |  (Vercel / CF)   |
                    +--------+---------+
                             |
              +--------------+--------------+
              |                             |
    +---------v---------+       +-----------v-----------+
    |   Next.js SSR/SSG |       |    CMS Admin SPA      |
    |   (Public Website)|       |    (React)            |
    +--------+----------+       +-----------+-----------+
             |                              |
    +--------v------------------------------v---------+
    |              API Layer (Node.js)                 |
    |  +-------------------+  +-----------------------+|
    |  | Content Delivery  |  | CMS Admin API         ||
    |  | API (Public,      |  | (Authenticated,       ||
    |  |  Cached, Read-Only|  |  Read-Write)          ||
    |  +--------+----------+  +-----------+-----------+|
    +-----------|---------------------|----------------+
                |                     |
    +-----------v---------------------v----------------+
    |                  PostgreSQL                       |
    |  (Content, Users, Audit Logs, Media Metadata)    |
    +--------------------------------------------------+
                            |
    +-----------------------v--------------------------+
    |           Redis (Caching + Sessions)             |
    +--------------------------------------------------+
                            |
    +-----------------------v--------------------------+
    |           S3 / CDN (Media Storage)               |
    +--------------------------------------------------+
```

**Key architectural decisions:**

- **Content Delivery API** (`/api/public/content/...`): Public, read-only, heavily cached (Redis with 5-min TTL, invalidated on publish). This API is consumed by the Next.js frontend for SSR/SSG page generation.
- **CMS Admin API** (`/api/content/...`, `/api/users/...`, etc.): Authenticated via JWT in httpOnly cookies, enforces RBAC on every request. Supports content CRUD, workflow transitions, media management, and user administration.
- **Separation of read and write paths**: The public content API (read-only, high traffic) is independently scalable from the CMS editing API (read-write, lower traffic).

### 4.3 Environment Strategy

| Environment | Purpose | URL Pattern | Data |
|---|---|---|---|
| **Development** | Internal development and feature building | `dev.omnichat.ai` | Seed data |
| **UAT** | Client review and acceptance testing | `uat.omnichat.ai` | Anonymised production snapshot |
| **Production** | Live site -- go-live upon UAT sign-off | `omnichat.ai` | Real data |

Each environment is a complete, independent deployment of the full stack (frontend, API, database, CMS).

### 4.4 CI/CD Pipeline

**Pipeline tool:** GitHub Actions

```
Push --> Lint (ESLint + Prettier) --> Unit Tests --> Build --> Integration Tests
--> Deploy to Staging --> Smoke Tests --> Manual QA / UAT --> Deploy to Production
```

**Pipeline requirements:**
- All pull requests require at least one code review before merge.
- Builds fail on lint errors, type errors (TypeScript), and test failures.
- Dependency vulnerability scanning (Snyk or Dependabot) runs on every build -- builds blocked on critical/high CVEs with no available patch.
- Database migrations run as a separate step before deploying application code.
- Zero-downtime deployments (rolling updates or blue-green) for production.
- Conventional commits enforced: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`.

### 4.5 Performance Targets

| Metric | Target | What It Measures |
|---|---|---|
| **LCP** | < 2.5s | Largest Contentful Paint -- loading performance |
| **INP** | < 200ms | Interaction to Next Paint -- responsiveness |
| **CLS** | < 0.1 | Cumulative Layout Shift -- visual stability |
| **TTFB** | < 800ms | Time to First Byte -- server response time |
| **CDN Cache Hit Rate** | > 95% | Percentage of requests served from edge cache |
| **API Response Time (p95)** | < 300ms | 95th percentile CMS API response |
| **CMS Initial Page Load** | < 2s | CMS admin interface load time |

**Performance implementation requirements (per responsive_website_code_practice.md):**

- Images: WebP/AVIF with JPEG/PNG fallback; `srcset` for responsive images; lazy-load below fold; always specify `width` and `height` attributes to prevent CLS.
- Font loading: `font-display: swap`; preload critical font files; use `woff2` format.
- CSS: Inline critical above-the-fold CSS; code-split by route (handled by Next.js).
- JavaScript: Code-split by route; use `defer`/`async` for non-critical scripts; eliminate unused JS.
- Compression: Brotli (preferred) or Gzip on all text responses.
- Caching: `Cache-Control` and `ETag` headers on all static assets; long-lived cache (1 year) for versioned assets.

### 4.6 Responsive Development Standards

Per responsive_website_code_practice.md, the following standards apply to all frontend development:

#### Mobile-First Approach

- Design and code for small screens first, then progressively enhance for larger screens.
- All CSS begins with mobile base styles; larger breakpoints added via `min-width` media queries.
- Aligns with Google's mobile-first indexing -- the mobile version is what gets crawled and ranked.

#### Fluid Layouts

- Use CSS Grid for 2-dimensional layouts and Flexbox for 1-dimensional layouts.
- Prefer `auto-fit` + `minmax()` over fixed column counts for natural responsiveness.
- Avoid hardcoded pixel widths for layout containers.

#### Container Queries

- Use **media queries** for page-level layout decisions.
- Use **container queries** for self-contained component responsiveness -- essential for reusable design system components.

```css
.card-container {
  container-type: inline-size;
}

@container (min-width: 400px) {
  .card {
    flex-direction: row;
  }
}
```

#### CSS Custom Properties

- All design tokens implemented as CSS custom properties (`--oc-*` prefix per design-system.md Section 13.2).
- Breakpoint values managed via Sass variables or PostCSS `@custom-media` (CSS custom properties cannot be used inside `@media` queries).
- CSS class naming: BEM convention prefixed with `oc-` (e.g., `oc-hero__title--large`).

#### Relative Units

| Use Case | Preferred Unit | Avoid |
|---|---|---|
| Font size | `rem`, `clamp()` | `px` |
| Spacing (padding/margin) | `rem`, `em` | `px` |
| Layout width | `%`, `vw`, `ch` | `px` |
| Full-screen height | `dvh`, `svh` | `vh` (broken on mobile due to browser toolbar) |
| Max width | `px` or `rem` is OK | -- |
| Line height | Unitless (e.g. `1.5`) | `px` |

#### Responsive Images

```html
<img
  src="image-800.jpg"
  srcset="image-400.jpg 400w, image-800.jpg 800w, image-1200.jpg 1200w"
  sizes="(max-width: 600px) 100vw, (max-width: 1024px) 50vw, 800px"
  alt="Descriptive alt text"
  width="800"
  height="450"
  loading="lazy"
  decoding="async"
/>
```

- Use `<picture>` element for art direction (different images for different viewports).
- Use `object-fit: cover` with `aspect-ratio` for consistent image cropping.
- Preload the LCP image with `fetchpriority="high"`.

### 4.7 CMS API Design

Per CMS_bestpractice.md Section 4, the CMS exposes two distinct API surfaces:

#### Content Delivery API (Public)

- **Purpose:** Read-only API consumed by the Next.js frontend for SSR/SSG.
- **Authentication:** None required (public).
- **Caching:** Redis with 5-minute TTL; cache invalidated on content publish.
- **Endpoint pattern:** `GET /api/public/content/:pageId/:sectionId/:lang`
- **Response format:** Consistent JSON envelope with `success`, `data`, and `meta` fields.

#### CMS Admin API (Authenticated)

- **Purpose:** Content CRUD, workflow transitions, media management, user administration.
- **Authentication:** JWT in `httpOnly`, `Secure`, `SameSite=Strict` cookies.
- **Authorization:** RBAC middleware on every request; language and page-group scoping enforced.
- **API style:** RESTful conventions.
- **Validation:** All inputs validated server-side using schema validation (Zod or Joi). Client-side validation is a UX convenience, not a security measure.
- **Pagination:** All list endpoints paginated. Cursor-based for audit logs (high-volume, append-only); offset-based for content/user lists.

#### Content Preview API

- **Endpoint:** `GET /api/preview/content/:pageId/:lang?token=xxx`
- **Purpose:** Serves draft (unpublished) content for preview.
- **Security:** Short-lived (15-minute) signed JWT tokens scoped to specific page + language combination.

---

## 5. Security & Compliance

### 5.1 Security Posture

Enterprise-grade security is applied across every layer -- from code to infrastructure to compliance. All security requirements are based on the cyber_security_bestpractice.md standards and the proposal's security commitments.

### 5.2 OWASP Top 10 Mitigations

All OWASP Top 10 (2021) vulnerabilities are addressed during development:

| OWASP Category | Mitigation |
|---|---|
| **A01: Broken Access Control** | RBAC enforced at API layer on every request (not just UI); language and page-group scoping; maker-checker separation for content workflow |
| **A02: Cryptographic Failures** | AES-256 encryption at rest; TLS 1.2+ in transit; Argon2id for password hashing; secrets managed via environment variables injected from secrets manager |
| **A03: Injection** | Parameterised queries exclusively (never concatenate user input into SQL); input validation at API boundary; schema validation via Zod/Joi |
| **A04: Insecure Design** | Threat modelling during design phase; abuse case definition; security requirements in acceptance criteria |
| **A05: Security Misconfiguration** | Security headers configured (see Section 5.3); environment-specific configs; no default credentials; debug logging disabled in production |
| **A06: Vulnerable Components** | Dependency scanning (Snyk/Dependabot) in CI/CD; builds blocked on critical/high unpatched CVEs; pinned dependency versions with lock files |
| **A07: Authentication Failures** | Account lockout after 5 failed attempts (15-min cooldown per IP + username); short-lived JWTs; session timeout after 60 min inactivity |
| **A08: Data Integrity Failures** | Subresource Integrity (SRI) for third-party scripts; signed build artifacts; CI/CD pipeline hardening |
| **A09: Logging & Monitoring Failures** | Structured JSON logging with correlation IDs; audit log for all security-relevant events; centralised log aggregation |
| **A10: Server-Side Request Forgery** | Allowlist-based validation for all server-side outbound URLs; block requests to internal/private IP ranges (10.x, 172.16.x, 169.254.169.254); disable HTTP redirects in server-side HTTP clients |

### 5.3 Transport Security & HTTP Headers

**HTTPS enforcement:**
- HTTPS enforced across all surfaces (website, CMS admin, API).
- HSTS enabled: `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- Domain submitted to HSTS preload list.

**Security headers (applied to all responses):**

| Header | Value | Purpose |
|---|---|---|
| `Content-Security-Policy` | Strict allowlist; no `unsafe-inline`/`unsafe-eval` | Prevent XSS and data injection |
| `X-Content-Type-Options` | `nosniff` | Prevent MIME type sniffing |
| `X-Frame-Options` | `DENY` | Prevent clickjacking (legacy; CSP `frame-ancestors 'none'` as modern replacement) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Control referrer information |
| `Permissions-Policy` | Disable unused browser features (camera, mic, geolocation) | Reduce attack surface |

CSP reporting enabled via `report-to` directive to detect violations in production.

### 5.4 Authentication Security

| Measure | Implementation |
|---|---|
| **Token storage** | JWT in `httpOnly`, `Secure`, `SameSite=Strict` cookies. Never store tokens in localStorage. |
| **Token lifetime** | Short-lived access tokens (15-60 minutes) with longer-lived refresh tokens. |
| **Password hashing** | Argon2id (preferred). Never MD5/SHA-1/SHA-256 alone. |
| **Account lockout** | 5 failed login attempts --> 15-minute cooldown. Tracked per IP + username pair in Redis with TTL. Counter resets on successful login. |
| **Session timeout** | 60 minutes of inactivity (configurable). |
| **CSRF protection** | SameSite cookie + CSRF token header for state-changing requests. |
| **Session invalidation** | Sessions invalidated server-side on logout (session store in Redis). |
| **Rate limiting** | 10 req/sec per IP on authentication endpoints. Return `429 Too Many Requests` with `Retry-After` header. |

### 5.5 Role-Based Access Control (RBAC)

Three CMS user roles with strictly enforced permissions:

| Role | Permissions |
|---|---|
| **Super Admin** | Full access: user management, site settings, all content CRUD, publish, scheduling, widget configuration |
| **Admin** | Content CRUD, publish, scheduling across all languages; cannot manage users or site settings |
| **Normal User** | Create and edit draft content only; cannot publish or schedule |

**RBAC enforcement rules:**
- Permissions enforced at the API layer on every request via middleware chain: `authenticate` --> `requireRole` --> `requireLanguageAccess` --> `requirePageAccess`.
- Never rely on UI-only permission hiding. Every permission must be enforced server-side.
- Hide (do not just disable) UI elements the user cannot access -- disabling creates confusion about why an action is unavailable (NNG: Minimalist design).
- The last active Super Admin cannot be deactivated.
- Users cannot deactivate their own accounts.

### 5.6 Data Encryption

| Layer | Standard | Implementation |
|---|---|---|
| **At rest** | AES-256 | Database encryption (PostgreSQL TDE or disk-level encryption); S3 server-side encryption with customer-managed keys (CMK) |
| **In transit** | TLS 1.2+ | All communication between client and server, and between internal services. Disable fallback to plaintext. |
| **Password storage** | Argon2id | Industry-leading memory-hard hashing algorithm; cost parameters tuned to environment |
| **Backup encryption** | AES-256 | All database backups and media backups encrypted at rest |

### 5.7 Input Handling & Output Encoding

- **Input validation:** Validate all input at the API boundary -- type, length, range, format. Allowlist over denylist.
- **Parameterised queries:** Use prepared statements exclusively. Never concatenate user input into SQL.
- **Rich text sanitisation:** Allowlist-based HTML sanitisation for all rich text content (DOMPurify or equivalent server-side).
- **Output encoding:** Context-aware encoding for all outputs (HTML-encode for HTML context, URL-encode for URL context).
- **File upload validation:** Check MIME type (not just extension), magic bytes, and enforce file size limits (10 MB max) on the server side.
- **Framework escaping:** Use React JSX auto-escaping; never bypass with `dangerouslySetInnerHTML` without sanitisation.

### 5.8 Dependency & Supply Chain Security

- **Vulnerability scanning:** Snyk or Dependabot integrated into CI/CD pipeline; runs on every build.
- **Build blocking policy:** Builds blocked on critical/high CVEs with no available patch.
- **Dependency pinning:** All dependency versions pinned; lock files committed to version control.
- **Lockfile-only installs:** CI uses `npm ci` (not `npm install`) to ensure reproducible builds.
- **License compliance:** Automated license scanning; MIT, BSD, Apache 2.0 approved; GPL/AGPL require legal review.
- **SRI:** Subresource Integrity attributes on all third-party scripts and CDN resources.
- **SBOM:** Software Bill of Materials maintained for all production dependencies.

### 5.9 Patching SLA

Security patches applied according to the following tiered SLA:

| Severity | Definition | Patching SLA |
|---|---|---|
| **Actively Exploited Zero-Day** | Listed in CISA KEV; active exploitation confirmed | **24-48 hours** |
| **Critical** | CVSS 9.0+; no known exploitation | **72 hours** |
| **High** | CVSS 7.0-8.9 | **7 days** |
| **Medium** | CVSS 4.0-6.9 | **30 days** |

### 5.10 Content Security Policy (CSP)

A strict Content Security Policy is configured across all pages:

- Default to `default-src 'self'`.
- Allowlist specific origins for scripts (Google Analytics, Google Tag Manager, HubSpot), styles, images, fonts, and connect sources.
- No `unsafe-inline` or `unsafe-eval` -- use nonces or hashes for inline scripts where absolutely necessary.
- `frame-ancestors 'none'` to prevent embedding in third-party frames.
- CSP reporting enabled to detect and alert on policy violations.
- CSP policies documented and reviewed during security testing.

### 5.11 SSRF Prevention

- Validate and allowlist all server-side outbound URLs.
- Block requests to internal/private IP ranges (10.x, 172.16.x, 192.168.x, 169.254.169.254).
- Disable HTTP redirects in server-side HTTP clients or re-validate after redirect.
- Use network-level controls to prevent application servers from reaching cloud metadata endpoints.

### 5.12 Data Privacy & Compliance

#### PDPO (Hong Kong Personal Data Privacy Ordinance)

- Privacy by design: data minimisation, purpose limitation, retention limits.
- Cookie consent banner with granular opt-in/opt-out for analytics and marketing cookies.
- Privacy policy page accessible from all pages (footer link).
- Data subject access request (DSAR) process documented.

#### GDPR (General Data Protection Regulation)

- Applicable to EU visitors accessing the site.
- Consent management implemented for cookie tracking.
- Records of Processing Activities (ROPA) maintained.
- Right to erasure supported -- user data deletable upon verified request.
- Data retention policy: audit logs retained for 2 years with user ID pseudonymisation after that period (per CMS_bestpractice.md Section 14.2).

#### Compliance Implementation

- Cookie consent mechanism: Granular categories (Necessary, Analytics, Marketing); defaults to necessary-only.
- GA4 and HubSpot tracking scripts loaded only after explicit consent.
- Privacy Impact Assessment (PIA) conducted for features handling PII (demo request forms, newsletter signups).

### 5.13 Security Testing

| Test Type | Frequency | Tool / Method |
|---|---|---|
| **SAST / SCA** | Every CI build | Snyk, ESLint security rules |
| **DAST** | Weekly (automated) | OWASP ZAP |
| **Penetration Testing** | Before go-live; then quarterly | Third-party security firm |
| **Dependency Audit** | Every CI build | Snyk / Dependabot |
| **CSP Monitoring** | Continuous | CSP `report-to` endpoint |
| **SSL/TLS Validation** | Monthly | SSL Labs scan (target: A+ rating) |

### 5.14 Secrets Management

- Never hardcode secrets in source code or configuration files.
- Use environment variables as delivery mechanism, injected from a secrets manager (AWS Secrets Manager or HashiCorp Vault).
- Secrets cannot leak through error pages, logging, process listing, or child process inheritance.
- All secrets rotated on suspected compromise.
- Separate secrets per environment (Development, UAT, Production).

### 5.15 Audit Logging

All security-relevant events are logged to an immutable, append-only audit log:

| Category | Actions Logged |
|---|---|
| **Authentication** | login, logout, failed_login, lockout, session_timeout |
| **Authorization** | access_denied, role_change, permission_change |
| **Content** | created, updated, submitted, approved, rejected, published, unpublished, scheduled |
| **Media** | uploaded, deleted, metadata_updated |
| **Users** | user_created, user_edited, user_deactivated, password_reset |
| **Settings** | settings_changed |

Every audit entry includes: user ID, action, timestamp, IP address, user agent, affected item, and language. For content changes, both old and new values are stored for diff viewing. No UPDATE or DELETE operations permitted on the audit log through the application layer.

---

## 6. Content Management System (CMS)

### 6.1 General Requirements

- Web-based admin interface in **English**.
- Up to **33 widgets/components** available for page building.
- WYSIWYG or block-based page editor for content assembly.
- API-driven content delivery for frontend consumption (headless architecture).
- Separate read and write paths: public Content Delivery API (read-only, cached) vs CMS Admin API (authenticated, read-write).

### 6.2 Widget/Component List (up to 30)

| # | Widget | Description |
|---|---|---|
| 1 | Hero Banner | Full-width banner with heading, subheading, CTA, background image/video |
| 2 | Feature Grid | Grid layout showcasing features with icons and descriptions |
| 3 | Feature Detail | Detailed feature section with image/animation + text |
| 4 | Solution Card List | Cards linking to solution detail pages |
| 5 | Case Study Card | Thumbnail, title, excerpt, link to full case study |
| 6 | Testimonial Carousel | Client quotes with logo, name, and role |
| 7 | CTA Banner | Call-to-action section with heading, text, and button |
| 8 | Stats/Numbers | Animated counters for key metrics |
| 9 | Logo Wall | Client/partner logo showcase |
| 10 | Accordion/FAQ | Expandable Q&A section |
| 11 | Tab Content | Tabbed content panels |
| 12 | Image + Text | Side-by-side image and text block (left/right variants) |
| 13 | Video Embed | YouTube/Vimeo embed with optional overlay |
| 14 | Blog Listing | Filterable grid of blog posts |
| 15 | Blog Article | Rich text article with table of contents |
| 16 | Contact/Demo Form | HubSpot-integrated form section |
| 17 | Pricing Table | Tiered pricing comparison |
| 18 | Navigation Header | Global header with logo, nav links, language switcher, CTA |
| 19 | Footer | Site footer with links, social icons, legal links |
| 20 | Breadcrumb | Page location breadcrumb navigation |
| 21 | Related Content | Auto/manual related articles or case studies |
| 22 | Newsletter Signup | Email capture form |
| 23 | Rich Text | General rich text content block |
| 24 | Image Gallery | Lightbox-enabled image gallery |
| 25 | Comparison Table | Feature comparison across plans/products |
| 26 | Timeline | Chronological event/milestone display |
| 27 | Team/People | Team member cards with photo, name, role |
| 28 | Social Proof | Integration badges, awards, certifications |
| 29 | Announcement Bar | Top-of-page dismissible notification bar |
| 30 | Custom HTML/Embed | Embed third-party scripts or custom HTML |

### 6.3 User Roles & Permissions

| Role | Permissions |
|---|---|
| **Super Admin** | Full access: user management, site settings, all content CRUD, publish, scheduling, widget configuration |
| **Admin** | Content CRUD, publish, scheduling across all languages. Cannot manage users or site settings |
| **Normal User** | Create and edit draft content only. Can submit for review. Cannot publish or schedule |

- Maker-checker separation: the user who submits content must NOT be the same user who approves it (enforced at API level).
- The last active Super Admin cannot be deactivated.

### 6.4 Content Workflow

```
draft      -> pending     (Submit for Review)
rejected   -> pending     (Re-submit)
pending    -> approved    (Approve)
pending    -> rejected    (Reject -- requires comment)
approved   -> published   (Publish)
approved   -> scheduled   (Schedule -- with datetime in HKT)
scheduled  -> published   (System -- automated at scheduled_at)
scheduled  -> draft       (Cancel schedule)
published  -> draft       (Rollback -- creates new draft)
```

Invalid transitions rejected at the API level.

### 6.5 Content Scheduling

- Date/time picker defaults to HKT (UTC+8), timezone-aware.
- Scheduled badge colour: amber (`color-warning` per design system).
- Background job checks every minute and publishes past-due items.
- Both publish and unpublish (expire) scheduling supported.

### 6.6 Autosave & Editing

- Drafts auto-save every **30 seconds** (debounced). "Saving..." / "Saved" indicator displayed.
- Navigating away with unsaved changes triggers confirmation dialog.

### 6.7 Content Versioning

- Version number increments on every publish (not every save).
- Last **10 versions** retained for rollback.
- Rollback creates a new draft from a selected historical version.

### 6.8 Content Preview

- Preview endpoint: `GET /api/preview/content/:pageId/:lang?token=xxx`
- Signed JWT tokens, 15-minute expiry, scoped per page + language.
- Preview button in editor opens new browser tab.

### 6.9 Media Management

- Supported formats: JPG, PNG, WebP, SVG, GIF (10 MB limit).
- Responsive variants generated on upload: thumbnail (200px), medium (800px), original.
- WebP/AVIF auto-generated for supported formats.
- Alt text required for all uploads (accessibility).
- CDN delivery; CMS never serves binary media directly.

### 6.10 Multilingual Content

- 7 language variants managed independently (see Section 7).
- Per-language content independence: editing EN never affects zh-TW.
- Language progress bars on dashboard showing completion percentage.
- "Copy from EN" creates draft (never auto-publishes).
- Staleness tracking: when source language updates, target languages flagged as "potentially stale".

### 6.11 Section-Level Batch Workflow

```
POST /api/content/:pageId/:sectionId/submit?lang=zh-TW
POST /api/content/:pageId/:sectionId/approve?lang=zh-TW
POST /api/content/:pageId/:sectionId/reject?lang=zh-TW
POST /api/content/:pageId/:sectionId/publish?lang=zh-TW
```

### 6.12 Character Limit Validation

- Real-time counter: `"42 / 80 chars"`.
- At **80%**: counter turns amber. At **100%**: counter turns red.
- Submit blocked if any field exceeds its limit.
- Meta title: 60 chars. Meta description: 155 chars. Headlines/CTA: 80 chars.

---

## 7. Multilingual Support

### 7.1 Language Versions

| # | Language | Region | URL | Status |
|---|---|---|---|---|
| 1 | Traditional Chinese | Hong Kong | `/zh-hk/` | In scope |
| 2 | Traditional Chinese | Taiwan | `/zh-tw/` | In scope |
| 3 | Simplified Chinese | Mainland China | `/zh-cn/` | In scope |
| 4 | English | Hong Kong | `/en-hk/` | In scope |
| 5 | English | Southeast Asia | `/en-sea/` | In scope |
| 6 | English | Global | `/en/` (default) | In scope |
| 7 | Japanese | Japan | `/ja/` | Optional (Section 16) |

### 7.2 hreflang Implementation

Full bidirectional hreflang tags on every page including `x-default` pointing to `/en/`. Per-language XML sitemaps with hreflang annotations.

### 7.3 Language Switcher

Persistent in header, keyboard-accessible. Navigates to equivalent page in target locale. Falls back to locale homepage if target page unpublished.

### 7.4 CJK Typography

- CJK-optimised font stacks per locale (PingFang, Noto Sans CJK, Microsoft YaHei).
- Line height 1.8-2.0x for CJK (vs 1.5-1.6x for Latin).
- Full-width punctuation for Chinese and Japanese.

---

## 8. SEO Strategy

### 8.1 Technical SEO

- SSR/SSG via Next.js for search engine indexability.
- Dynamic XML sitemaps per language. robots.txt configured. Canonical URLs on every page.
- Custom 404 page. Clean URL structure (lowercase, hyphenated, max 3 levels deep).

### 8.2 On-Page SEO

- Meta titles: 50-60 chars. Meta descriptions: 120-155 chars. Unique per page per language.
- One H1 per page. Logical heading hierarchy.
- Image alt text, descriptive file names.
- Open Graph and Twitter Card meta tags on every page.

### 8.3 Structured Data (JSON-LD)

| Schema | Pages | Rich Result |
|---|---|---|
| Organization | All (global) | Knowledge panel |
| BreadcrumbList | All with breadcrumbs | Breadcrumb trail |
| Article/BlogPosting | Blog, case studies | Article rich result |
| SoftwareApplication | Pricing | Software listing |

### 8.4 301 Redirect Mapping

Comprehensive old-to-new URL mapping. Server/CDN-level redirects. No chains. Post-migration monitoring for 3 months.

### 8.5 Core Web Vitals

LCP <= 2.5s, INP <= 200ms, CLS <= 0.1. Enforced in CI via Lighthouse.

### 8.6 AI & Search

Structured data helps AI systems cite content. Original case studies and proprietary data for content differentiation.

---

## 9. Data Tagging & Analytics

### 9.1 Stack

GA4 + GTM + HubSpot. Data layer (`window.dataLayer`) as single source of truth.

### 9.2 Event Taxonomy (snake_case, object_action)

| Event | Trigger | Properties |
|---|---|---|
| `page_viewed` | Every route change | page_title, page_language, page_path |
| `form_submitted` | Demo/contact/newsletter | form_name, utm_source/medium/campaign |
| `cta_clicked` | CTA buttons | button_name, button_location |
| `scroll_depth` | 25/50/75/100% | percent_scrolled |
| `file_downloaded` | Resource downloads | file_name, file_type |
| `language_switched` | Language change | from_language, to_language |

### 9.3 SPA Tracking

Virtual page views on Next.js route changes. DataLayer reset between navigations. Router lifecycle integration.

### 9.4 Consent Management

CMP compliant with GDPR/PDPO. GTM Consent Mode v2. Three tiers: full consent, analytics only, essential only.

### 9.5 Vendor Limits & Performance

GA4: max 25 custom params/event, 500 events. Tags must not add >100ms to INP or >200ms to LCP.

---

## 10. Testing Strategy

### 10.1 Test Pyramid

Unit ~60% | Integration ~25% | E2E ~10% | Manual ~5%

### 10.2 Unit Testing

Jest/Vitest. Min 80% coverage on critical modules. AAA pattern.

### 10.3 Integration Testing

Supertest + Testcontainers. Full content lifecycle, maker-checker, RBAC, workflow state transitions.

### 10.4 E2E Testing

Playwright. 20-50 critical journeys. Page Object Model. Cross-browser (Chrome, Safari, Firefox, Edge).

### 10.5 Accessibility Testing

axe-core in CI (WCAG 2.2 AA gate). eslint-plugin-jsx-a11y. Manual screen reader audits quarterly.

### 10.6 Performance Testing

Lighthouse CI with CWV budgets. Bundle size < 200KB JS gzipped. k6 load testing before launch.

### 10.7 Security Testing

SAST (Semgrep/CodeQL), SCA (Snyk), secrets scanning (gitleaks). All in CI, blocking on critical/high.

### 10.8 Visual Regression

Playwright screenshots. Baseline comparison on PRs.

### 10.9 UAT

2 rounds on UAT environment. Structured test scripts. Sign-off required before production.

---

## 11. Accessibility

### 11.1 Target

**WCAG 2.2 Level AA** on all public-facing pages and CMS admin.

### 11.2 Requirements

| Requirement | Standard |
|---|---|
| Colour contrast (normal text) | 4.5:1 minimum |
| Colour contrast (large text) | 3:1 minimum |
| Touch targets | 44x44px min, 48x48px recommended |
| Base font | 16px minimum |
| Browser zoom | Usable at 200% |

### 11.3 Keyboard & Screen Reader

All interactive elements keyboard-operable. Focus management in modals/drawers. VoiceOver + NVDA tested. Semantic HTML5 landmarks. Skip links.

### 11.4 Motion & Preferences

`prefers-reduced-motion`: animations reduced to 0.2s (not eliminated). `prefers-color-scheme`: dark mode tokens ready.

---

## 12. Observability & Incident Response

### 12.1 Logging

Structured JSON with correlation IDs. Never log PII/secrets.

### 12.2 APM

Datadog or equivalent. Monitor API p50/p95/p99, error rates, DB query performance.

### 12.3 Alerting

| Priority | Response | Resolution | Example |
|---|---|---|---|
| P1 Critical | 15 min | 4 hours | Site down, data breach |
| P2 Major | 30 min | 8 hours | Forms failing, language switching broken |
| P3 Medium | 4 hours | 3 business days | Widget not rendering |
| P4 Minor | 1 business day | 7 business days | Cosmetic issue |

### 12.4 Uptime

99.9% target. Synthetic health checks every 60s from multiple regions. Status page for client.

### 12.5 Incident Response

On-call rotation. Runbooks for common scenarios. Blameless post-mortems within 48h of P1/P2.

---

## 13. Project Management

### 13.1 Methodology

Agile Dual-Track. 2-week sprints. Weekly status reports. Sprint demos every 2 weeks.

### 13.2 Timeline (17 Weeks)

| Phase | Weeks | Deliverables |
|---|---|---|
| Phase 1: Discovery | 1-2 | Research, IA, sitemap, user flows |
| Phase 2: Design | 3-7 | Brand identity, wireframes, hi-fi UI |
| Phase 3: Development | 6-14 | CMS, 33 pages, integrations, SEO |
| Phase 4: UAT & Launch | 14-17 | Testing, UAT, go-live, training |

### 13.3 Team

| Role | Allocation |
|---|---|
| Project Manager | 30% throughout |
| UX/UI Designer | 80% Phase 1-2 |
| Tech Lead | 30% throughout |
| Frontend Developer(s) | 100% Phase 3 |
| Backend Developer(s) | 80% Phase 3 |
| QA Engineer | 20% Phase 3 & 4 |

### 13.4 Risk Management

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Content delays from client | Medium | High | Content deadlines at kickoff; placeholder content |
| Third-party API changes | Low | Medium | Adapter layer; monitor deprecation |
| Performance regression | Medium | Medium | Lighthouse CI; performance budgets |
| Multilingual content quality | Medium | High | Native speaker QA per locale |
| Scope creep | Medium | High | Change request process |
| Key personnel unavailability | Low | High | Cross-trained team; handover docs |

### 13.5 Change Request Process

Impact assessment within 2 business days. No out-of-scope work without written approval.

---

## 14. Deliverables

| # | Deliverable | Format |
|---|---|---|
| 1 | Market Research Report | PDF |
| 2 | Brand Identity Guideline | PDF (min. 8 pages) |
| 3 | Logo & Visual Assets | SVG, PNG, AI, EPS |
| 4 | Sitemap & IA Document | PDF / Figma |
| 5 | User Flow Diagrams | Figma |
| 6 | Wireframes (all templates) | Figma |
| 7 | UI Designs (Desktop, Tablet, Mobile) | Figma |
| 8 | User Training Manual | PDF / Online doc |
| 9 | UAT Test Scripts | Spreadsheet / Doc |
| 10 | 301 Redirect Map | Spreadsheet |
| 11 | Fully Responsive Website (33 pages x 7 languages) | Production deployment |
| 12 | Custom CMS with 33 widgets | Production deployment |

---

## 15. Assumptions & Exclusions

### Assumptions
- Client provides all copywriting and translations for 7 language versions.
- Client provides product screenshots, images, and case study content.
- HubSpot and GA4 accounts are client-owned; credentials shared.
- Domain DNS managed by client (with agency guidance).
- Maximum 2 rounds of design revisions per phase.

### Exclusions
- Ongoing content creation or copywriting.
- Ongoing SEO retainer or link building.
- Custom app development beyond CMS scope.
- Hosting infrastructure and ongoing costs.
- Third-party tool subscriptions (HubSpot, GA4, etc.).
- Native mobile app development.

---

## 16. Terms & Validity

- **Validity:** 30 days from March 2026.
- **Payment:** 30% deposit | 30% design approval | 30% UAT entry | 10% go-live.
- **IP:** All deliverables become client property upon full payment.
- **Warranty:** 3-month post-launch bug-fix (defects only). SLA per Section 12.3.
- **Confidentiality:** This document is confidential and prepared exclusively for Omnichat.

---

*Document Version: 2.0 | Last Updated: 2026-03-17 | Prepared by: GreenTomato*
