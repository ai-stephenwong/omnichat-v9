<!-- last-updated: 2026-03-20 -->
# Omnichat Website Revamp — Epics, User Stories & Acceptance Criteria

## Document Control
| Field | Value |
|-------|-------|
| Document ID | OMNI-EPICS-2026 |
| Version | 2.1 |
| Last Updated | 2026-03-17 |
| Owner | Product Owner — Omnichat Website Revamp |
| Source Reference | specification.md v2.0, CMS_bestpractice.md v2.0, epic_story_ac_at_structure.md |

---

## Client Business Model: Omnichat

### Company Overview
- **Company Name**: Omnichat
- **Industry / Sector**: Omnichannel Commerce Communication / SaaS
- **Geographic Markets**: Hong Kong, Taiwan, Singapore, Malaysia, Thailand, China (WeChat), Japan
- **Target Company Size**: 50-2,000 employees; mid-market to enterprise (above $5M USD annual revenue)
- **Stage**: Growth

### Core Value Proposition
Omnichat unifies WhatsApp, LINE, Instagram, Messenger, WeChat, TikTok, Live Chat and more into one AI-powered platform — built for retail brands across Asia to turn conversations into revenue. The platform is positioned as **revenue infrastructure**, not a messaging tool.

### Strategic Pillars
1. **Revenue-First Positioning** — Shift the brand narrative to emphasise attributable, repeatable revenue from messaging channels
2. **Social-to-Sale Architecture** — Design the site around the complete FB/IG to Chat to Purchase to Repeat loop
3. **Asia-Native Intelligence** — 7 native channels across 7 markets with first-party conversational data

### User Personas

#### Website Visitor Personas
| Persona Name | Segment | Role | Goals | Tech Proficiency |
|-------------|---------|------|-------|-----------------|
| "Rachel the Retail CMO" | Enterprise Retail | Marketing Leader | Find a platform that drives measurable revenue from social channels | Medium |
| "David the Digital Manager" | Mid-Market Brand | Digital / E-commerce Manager | Evaluate features, compare with competitors, request a demo | High |
| "Fiona the Founder" | SME / D2C Brand | Founder / Owner | Quickly understand pricing, see social proof, start a trial | Low-Medium |
| "Tom the Tech Lead" | Enterprise | IT / Engineering Lead | Evaluate integrations, security, API capabilities | High |
| "Claire the Content Marketer" | Any Segment | Marketing Team | Find resources, case studies, blog content for internal buy-in | Medium |

#### CMS Personas
| Persona Name | Segment | Role | Goals | Tech Proficiency |
|-------------|---------|------|-------|-----------------|
| "Admin Amy" | Internal | CMS Administrator (Super Admin / Admin) | Manage users, publish content, configure site settings, oversee workflow approvals | High |
| "Editor Emma" | Internal | CMS Normal User (Editor) | Create and edit draft content, submit for review, manage media assets | Medium |

---

## Hierarchy Overview

```
Portfolio Vision: Transform omnichat.ai into a revenue-conversion engine for Asia's social-first brands
  └── EPIC-001: Homepage & Brand Experience
  └── EPIC-002: Global Navigation & Information Architecture
  └── EPIC-003: Solutions Pages (4 pages)
  └── EPIC-004: Platform & Channel Pages (8 pages)
  └── EPIC-005: Features Pages (5 pages)
  └── EPIC-006: Industries Pages (4 pages)
  └── EPIC-007: Customer Social Proof (3 pages)
  └── EPIC-008: Conversion & Lead Generation
  └── EPIC-009: Multilingual & Localisation
  └── EPIC-010: SEO & Data Tagging
  └── EPIC-011: CMS & Content Management
  └── EPIC-012: Security, Performance & Accessibility
  └── EPIC-013: Observability & Incident Response
```

---

# EPIC-001: Homepage & Brand Experience

## Business Context
- **Portfolio Theme**: Revenue-First Digital Presence
- **Target Quarter**: Q2 2026
- **Investment Category**: Growth

## Problem Statement
The current omnichat.ai website positions Omnichat as an "omnichannel messaging tool" rather than a revenue infrastructure platform. The homepage does not effectively communicate the social-to-sale value proposition or create urgency for conversion.

## Hypothesis / Benefit Statement
**We believe** a redesigned homepage with revenue-first messaging, social proof, visual storytelling, and clear CTAs
**will result in** increased demo bookings and reduced bounce rate
**We will know we have succeeded when** homepage-to-demo conversion rate increases by 50%

## Success Metrics (KPIs)
| Metric | Current Baseline | Target | Measurement Method |
|--------|-----------------|--------|-------------------|
| Homepage bounce rate | TBD | < 40% | GA4 |
| Homepage to Demo CTA click rate | TBD | > 5% | GA4 Event |
| Average time on page | TBD | > 90s | GA4 |

## Scope
### In Scope
- Hero section with headline, sub-headline, CTAs, social proof
- Channel marquee/ticker
- Photo gallery with interactive hover reveals
- Stats bar with key metrics
- Solutions grid (4 solution cards)
- Platform editorial section (features highlight)
- Industries grid (4 industry cards)
- Case studies section (3 featured case studies)
- Integrations showcase
- Final CTA section

### Out of Scope
- Blog content creation
- Individual solution/feature page design (separate epics)
- CMS widget development (EPIC-011)

## Non-Functional Requirements (NFRs)
- **Performance**: LCP < 2.5s; INP < 200ms; CLS < 0.1; TTFB < 800ms
- **Accessibility**: WCAG 2.2 AA compliance
- **Responsive**: Desktop (1440px), Tablet (768px), Mobile (375px) — full 7-breakpoint scale; Grid columns: Mobile 1, Tablet 3, Desktop 6

## Features
| Feature ID | Feature Name | Priority |
|-----------|-------------|----------|
| FEAT-001 | Hero Section | Must |
| FEAT-002 | Channel Marquee | Should |
| FEAT-003 | Photo Gallery with Interactive Reveals | Should |
| FEAT-004 | Stats Bar | Must |
| FEAT-005 | Solutions Grid | Must |
| FEAT-006 | Editorial Platform Section | Must |
| FEAT-007 | Industries Grid | Must |
| FEAT-008 | Case Studies Section | Must |
| FEAT-009 | Integrations Showcase | Should |
| FEAT-010 | Final CTA Section | Must |

---

### User Story: US-001 — Hero Section with Brand Messaging & CTAs

#### Parent
- **Feature**: FEAT-001 Hero Section
- **Epic**: EPIC-001 Homepage & Brand Experience

#### Story
**As a** first-time website visitor (Rachel the Retail CMO)
**I want to** immediately understand Omnichat's revenue-first value proposition and see clear actions I can take
**So that** I can quickly decide whether to explore further or book a demo

#### Acceptance Criteria

##### AC-1: Hero content renders correctly
```gherkin
Scenario: Hero section displays all required elements on desktop
  Given the visitor lands on the homepage on a desktop browser (>=1440px)
  When the page finishes loading
  Then the hero section occupies full viewport height (min-height: 100vh)
  And a trust badge reading "Trusted by 10,000+ brands across Asia" is visible with a pulsing green dot
  And the headline "Every channel. One conversation. Infinite revenue." is displayed
  And "Infinite revenue" has a gradient text effect (teal to jade)
  And a sub-headline describing Omnichat's unified platform is displayed
  And two CTA buttons are visible: "Book a Demo" (primary) and "Watch demo" (ghost/secondary)
  And a social proof section shows avatar placeholders and "4.8 from 400+ reviews on G2 & Capterra"
```

##### AC-2: Hero responsive behaviour
```gherkin
Scenario: Hero adapts to mobile viewport
  Given the visitor is viewing the homepage on a mobile device (<=375px)
  When the page loads
  Then the hero layout changes to a single-column stack (text above, photo below or hidden)
  And the headline font size scales down using clamp()
  And both CTA buttons remain visible and tappable (min 44x44px touch target)
```

##### AC-3: Hero CTA navigation
```gherkin
Scenario: Primary CTA navigates to Book a Demo page
  Given the visitor is viewing the hero section
  When the visitor clicks the "Book a Demo" button
  Then the visitor is navigated to /book-demo/
```

##### AC-4: Performance and accessibility
- Hero LCP image loads eagerly with `fetchpriority="high"` and explicit `width`/`height` attributes
- All text meets WCAG 2.2 AA contrast ratio (4.5:1 body, 3:1 large text)
- Trust badge animation respects `prefers-reduced-motion`

**Priority**: Must

---

### User Story: US-002 — Channel Marquee & Stats Bar

#### Parent
- **Feature**: FEAT-002 Channel Marquee, FEAT-004 Stats Bar
- **Epic**: EPIC-001 Homepage & Brand Experience

#### Story
**As a** website visitor (David the Digital Manager)
**I want to** see a continuous scrolling ticker of all supported channels and key platform metrics
**So that** I immediately understand the breadth of Omnichat's platform coverage and scale

#### Acceptance Criteria

##### AC-1: Marquee displays all channels
```gherkin
Scenario: Marquee ticker shows all supported channels
  Given the visitor scrolls past the hero section
  When the marquee section comes into view
  Then a continuously scrolling horizontal ticker displays items including: WhatsApp Business, LINE Official, Instagram DM, Facebook Messenger, Live Chat, WeChat, Omni AI Agent, Journey Builder
  And each item has an associated SVG icon and items are separated by dot separators
  And the animation loops seamlessly with no visible gap
```

##### AC-2: Marquee respects reduced motion
```gherkin
Scenario: Marquee pauses when user prefers reduced motion
  Given the visitor has prefers-reduced-motion enabled
  When the page loads
  Then the marquee ticker is static (no animation) and all channel items remain visible
```

##### AC-3: Stats bar displays four key metrics
```gherkin
Scenario: Stats bar renders with animated counters
  Given the visitor scrolls to the stats bar section
  When the section enters the viewport
  Then four stat blocks are displayed: "10K+" (Retail brands), "3.2x" (Higher CSAT), "40%" (Auto-reply rate), "98%" (WhatsApp open rate)
  And each stat block fades in with staggered delay via intersection observer
```

**Priority**: Should (Marquee), Must (Stats Bar)

---

### User Story: US-003 — Solutions Grid & Industries Grid

#### Parent
- **Feature**: FEAT-005 Solutions Grid, FEAT-007 Industries Grid
- **Epic**: EPIC-001 Homepage & Brand Experience

#### Story
**As a** website visitor (Rachel the Retail CMO)
**I want to** see Omnichat's four core solutions and four target industries with visual cards
**So that** I can identify which solution and industry vertical is relevant to my business

#### Acceptance Criteria

##### AC-1: Solutions grid displays 4 cards
```gherkin
Scenario: Solutions section renders four cards in a 2x2 grid
  Given the visitor scrolls to the Solutions section
  When the section loads
  Then an eyebrow label "Solutions" and title "Built for every retail outcome" are displayed
  And four solution cards are shown: Customer Service, Marketing & Engagement, OMO Sales, Social CDP
  And each card contains a background photo, numbered tag (01-04), title, hover-reveal description, and "Explore solution" link
  And clicking a card navigates to the respective solution detail page
```

##### AC-2: Industries grid displays 4 cards
```gherkin
Scenario: Industries section shows four vertical-specific cards
  Given the visitor scrolls to the Industries section
  When the section loads
  Then four industry cards are shown in a responsive grid: Retail & Fashion, Beauty & Cosmetics, Automotive, Travel & Hospitality
  And hovering a card reveals a performance metric (e.g., "4.2x revenue")
  And each card links to the corresponding industry detail page
```

##### AC-3: Responsive behaviour
- On tablet (768px): grids reduce to 2-column layouts
- On mobile (375px): grids stack to single column
- All card touch targets meet 44x44px minimum

**Priority**: Must

---

### User Story: US-004 — Case Studies Section, Integrations Showcase & Final CTA

#### Parent
- **Feature**: FEAT-008, FEAT-009, FEAT-010
- **Epic**: EPIC-001 Homepage & Brand Experience

#### Story
**As a** website visitor who has scrolled through the homepage
**I want to** see real customer success stories, integration badges, and a compelling final call-to-action
**So that** I build confidence in Omnichat's proven results and am motivated to take the next step

#### Acceptance Criteria

##### AC-1: Three case study cards displayed
```gherkin
Scenario: Case studies section shows three featured customer stories
  Given the visitor scrolls to the Case Studies section
  When the section loads
  Then three case study cards are shown: Chow Sang Sang, Pandora Asia Pacific, Watson's Group HK
  And each card has a header photo, brand name, customer quote, and key metric
  And hovering a card highlights it with teal border and lift effect
```

##### AC-2: Integrations showcase
```gherkin
Scenario: Integrations section shows partner badges
  Given the visitor scrolls to the Integrations section
  When the section loads
  Then integration badges are displayed including: Salesforce, HubSpot, Shopify, WooCommerce, Emarsys, Klaviyo, Google Analytics, Meta Ads Manager, Zapier, Make
  And a badge reads "+ 200 more integrations"
```

##### AC-3: Final CTA section
```gherkin
Scenario: Final CTA displays with immersive background and dual buttons
  Given the visitor scrolls to the final CTA section
  When the section loads
  Then headline "Start turning chats into revenue" is displayed
  And two buttons are visible: "Book a Demo" (primary) and "Explore solutions" (ghost)
  And both buttons navigate to their correct destinations
```

**Priority**: Must (Case Studies, CTA), Should (Integrations)

---

# EPIC-002: Global Navigation & Information Architecture

## Problem Statement
The current site uses confusing overlapping categories ("Platforms" vs "Products"). The revamp restructures navigation around visitor intent: what problem does it solve, which channels it supports, and proof it works.

## Hypothesis / Benefit Statement
**We believe** a restructured navigation with mega menus, mobile hamburger, breadcrumbs, and clear intent-based categories
**will result in** improved wayfinding and faster path to demo
**We will know we have succeeded when** navigation click-through rates increase by 30%

## Success Metrics
| Metric | Current Baseline | Target | Measurement Method |
|--------|-----------------|--------|-------------------|
| Nav CTR to key pages | TBD | +30% | GA4 Events |
| Pages per session | TBD | > 3.5 | GA4 |

---

### User Story: US-005 — Primary Navigation Bar

#### Parent
- **Epic**: EPIC-002 Global Navigation & IA

#### Story
**As a** website visitor
**I want to** see a clear, sticky navigation bar with the Omnichat logo, primary navigation links, language switcher, and CTA buttons
**So that** I can easily navigate the site from any page

#### Acceptance Criteria

##### AC-1: Navigation bar renders with all elements
```gherkin
Scenario: Navigation bar displays all required elements
  Given the visitor is on any page of the website
  When the page loads
  Then a navigation bar is fixed at the top of the viewport
  And the Omnichat logo (SVG mark + wordmark) links to the homepage
  And primary nav links include: Solutions, Platform, Features, Industries, Pricing, Customers
  And Solutions, Platform, Features, and Industries have dropdown chevron indicators
  And a language switcher button showing "EN" with a globe icon is visible
  And two action buttons are visible: "Log in" (ghost) and "Book a Demo" (primary CTA)
```

##### AC-2: Navigation scroll behaviour
```gherkin
Scenario: Navigation bar changes appearance on scroll
  Given the visitor is viewing any page
  When the visitor scrolls down past 40px
  Then the navigation bar background becomes more opaque with a subtle shadow
```

##### AC-3: Keyboard accessibility
```gherkin
Scenario: Navigation is keyboard accessible
  Given the visitor is using keyboard navigation
  When the visitor presses Tab through the navigation
  Then focus moves through logo, nav links, language switcher, Log in, Book a Demo in logical order
  And focused elements have visible focus indicators meeting WCAG 2.2 AA
```

**Priority**: Must

---

### User Story: US-006 — Mega Menu Dropdowns & Mobile Navigation

#### Parent
- **Epic**: EPIC-002 Global Navigation & IA

#### Story
**As a** website visitor (David the Digital Manager)
**I want to** see rich mega menu dropdowns on desktop and a hamburger menu on mobile
**So that** I can see all sub-pages at a glance and navigate directly to the most relevant one

#### Acceptance Criteria

##### AC-1: Solutions mega menu
```gherkin
Scenario: Solutions mega menu displays with 4 items
  Given the visitor hovers over "Solutions" in the navigation
  When the mega panel opens
  Then a 4-column grid shows: Customer Service, Marketing, OMO Sales, Social CDP
  And each item has an icon, title, one-line description, and links to its detail page
  And a "View all solutions" link is displayed
```

##### AC-2: Platform mega menu
```gherkin
Scenario: Platform mega menu shows channels and integration banner
  Given the visitor hovers over "Platform"
  When the mega panel opens
  Then 6 channel links are displayed: WhatsApp, Instagram, LINE, Messenger, Live Chat, WeChat & TikTok
  And an integration banner shows "1,000+ Integrations" with CTA "Explore integrations"
```

##### AC-3: Mobile hamburger navigation
```gherkin
Scenario: Navigation collapses to hamburger menu on mobile
  Given the visitor is on a mobile device (<=767px)
  When the page loads
  Then primary nav links are hidden behind a hamburger icon
  And tapping the hamburger opens a full-screen or slide-out mobile menu
  And all nav categories, language switcher, and CTA buttons are accessible
  And touch targets are at least 44x44px
```

##### AC-4: Screen reader compatibility
- All mega menu panels use `role="menu"` and `aria-expanded` attributes
- Mobile menu toggle announces open/close state to screen readers
- Skip link provided to bypass navigation

**Priority**: Must

---

### User Story: US-007 — Breadcrumbs & Footer Navigation

#### Parent
- **Epic**: EPIC-002 Global Navigation & IA

#### Story
**As a** website visitor
**I want to** see breadcrumb trails on interior pages and a comprehensive footer on all pages
**So that** I always know where I am in the site and can navigate to any section

#### Acceptance Criteria

##### AC-1: Breadcrumb navigation on interior pages
```gherkin
Scenario: Breadcrumbs display on solution detail page
  Given the visitor navigates to /en/solutions/customer-service
  When the page loads
  Then a breadcrumb trail shows: Home > Solutions > Customer Service
  And each breadcrumb segment is clickable and navigates to the correct page
  And BreadcrumbList structured data (JSON-LD) is present in the page source
```

##### AC-2: Footer displays complete navigation structure
```gherkin
Scenario: Footer renders with all navigation columns
  Given the visitor scrolls to the page footer
  When the footer loads
  Then the Omnichat logo and brand tagline are displayed
  And navigation columns are shown: Solutions, Platform, Industries, Company
  And social media icons, copyright notice, and legal links (Privacy Policy, Terms) are present
  And all footer links are functional (no 404 errors)
```

**Priority**: Must

---

# EPIC-003: Solutions Pages

## Problem Statement
The current site's "Products" section overloads solutions, features, and industries into one confusing category. Visitors cannot clearly map Omnichat to their business outcome.

## Hypothesis / Benefit Statement
**We believe** dedicated solution pages organized by business outcome
**will result in** higher engagement and faster demo conversion from outcome-first buyers
**We will know we have succeeded when** solutions page to demo conversion rate exceeds 8%

---

### User Story: US-008 — Solutions Overview Page

#### Parent
- **Epic**: EPIC-003 Solutions Pages

#### Story
**As a** website visitor (Rachel the Retail CMO)
**I want to** see all four solutions on one overview page with summaries and links to detail pages
**So that** I can quickly identify which solution matches my primary business challenge

#### Acceptance Criteria

##### AC-1: Overview page lists all solutions
```gherkin
Scenario: Solutions overview displays all four solutions
  Given the visitor navigates to /en/solutions/
  When the page loads
  Then four solution cards are displayed: Customer Service, Marketing & Engagement, OMO Sales, Social CDP
  And each card includes a title, summary description, key benefit metric, and "Learn more" link
  And a prominent "Book a Demo" CTA is visible
```

##### AC-2: Responsive layout
- Desktop: 2x2 grid; Tablet: 2-column; Mobile: single-column stack
- All images use responsive `srcset` with WebP/AVIF format

**Priority**: Must

---

### User Story: US-009 — Solution Detail Page Template

#### Parent
- **Epic**: EPIC-003 Solutions Pages

#### Story
**As a** website visitor (David the Digital Manager)
**I want to** view a detailed solution page explaining features, benefits, use cases, and social proof
**So that** I can build a business case for adopting Omnichat for this specific use case

#### Acceptance Criteria

##### AC-1: Solution detail page structure
```gherkin
Scenario: Solution detail page displays complete content
  Given the visitor navigates to a solution detail page (e.g., /en/solutions/customer-service)
  When the page loads
  Then the page includes: hero with solution title, key benefit metrics, feature breakdown, relevant use cases, industry-specific examples, customer testimonial, and "Book a Demo" CTA
  And the breadcrumb shows: Home > Solutions > [Solution Name]
```

##### AC-2: Four solution detail pages available
- Customer Service (`/solutions/customer-service`)
- Marketing & Engagement (`/solutions/marketing`)
- OMO Sales (`/solutions/omo-sales`)
- Social CDP (`/solutions/social-cdp`)

##### AC-3: Cross-linking
- Each solution page links to related features, relevant case studies, and the demo page
- Related solutions are suggested at the bottom of each page

**Priority**: Must

---

# EPIC-004: Platform & Channel Pages

## Problem Statement
Visitors need to verify that their preferred messaging channels are supported with deep integration, not just basic connectivity.

---

### User Story: US-010 — Platform Overview Page

#### Parent
- **Epic**: EPIC-004 Platform & Channel Pages

#### Story
**As a** website visitor (David the Digital Manager)
**I want to** see an overview of all channels Omnichat supports with links to detailed channel pages
**So that** I can understand the full platform scope before drilling into specific channels

#### Acceptance Criteria

##### AC-1: Platform overview lists all channels
```gherkin
Scenario: Platform overview displays all supported channels
  Given the visitor navigates to /en/platform/
  When the page loads
  Then cards for all 7 channels are displayed: WhatsApp, Messenger, Instagram, LINE, WeChat & TikTok, Live Chat, plus Integrations
  And each card shows a channel icon, name, brief description, and "Learn more" link
  And a "Book a Demo" CTA is visible
```

**Priority**: Must

---

### User Story: US-011 — Channel Detail Page Template

#### Parent
- **Epic**: EPIC-004 Platform & Channel Pages

#### Story
**As a** website visitor (David the Digital Manager)
**I want to** view a dedicated page for each messaging channel showing Omnichat's capabilities on that channel
**So that** I can assess whether Omnichat's integration depth meets our channel-specific requirements

#### Acceptance Criteria

##### AC-1: Channel page displays required content
```gherkin
Scenario: WhatsApp channel page shows complete information
  Given the visitor navigates to /en/platform/whatsapp
  When the page loads
  Then the page includes: channel-specific hero with WhatsApp branding, key capabilities (API features, automation, commerce), integration details, relevant case studies, and "Book a Demo" CTA
  And the page addresses channel-specific features (e.g., WhatsApp: Business API, catalog, payment flows, broadcast)
```

##### AC-2: Seven channel pages available
| Page | URL Slug | Priority |
|------|----------|----------|
| WhatsApp Business API | `/platform/whatsapp` | Must |
| Facebook Messenger | `/platform/messenger` | Should |
| Instagram | `/platform/instagram` | Must |
| LINE | `/platform/line` | Must |
| WeChat & TikTok | `/platform/wechat-tiktok` | Should |
| Website Live Chat | `/platform/live-chat` | Should |
| Integrations | `/platform/integrations` | Must |

##### AC-3: Integrations page with filtering
```gherkin
Scenario: Integrations page displays categorized list
  Given the visitor navigates to /en/platform/integrations
  When the page loads
  Then integrations are categorized: CRM (Salesforce, HubSpot), E-commerce (Shopify, WooCommerce, Magento), Marketing (Emarsys, Klaviyo), Automation (Zapier, Make), Support (Zendesk, Intercom)
  And a "200+ total integrations" indicator is prominent
```

**Priority**: Must

---

# EPIC-005: Features Pages

## Problem Statement
Visitors evaluating Omnichat need deep-dive pages on flagship capabilities to understand technical depth and business value.

---

### User Story: US-012 — Feature Detail Page Template

#### Parent
- **Epic**: EPIC-005 Features Pages

#### Story
**As a** website visitor (David the Digital Manager)
**I want to** view a detailed page for each flagship feature with capabilities, visual demos, and proof points
**So that** I understand the technical depth and business value of each feature

#### Acceptance Criteria

##### AC-1: Feature page content structure
```gherkin
Scenario: Omni AI feature page displays complete content
  Given the visitor navigates to /en/features/omni-ai
  When the page loads
  Then the page includes: feature-specific hero, capability breakdown, visual demo/screenshots, supported channels, performance metrics, relevant case study, and CTAs
  And the page clearly communicates the feature's value proposition
```

##### AC-2: Five feature pages available
| Page | URL Slug | Priority |
|------|----------|----------|
| Omni AI | `/features/omni-ai` | Must |
| Broadcast & Campaigns | `/features/broadcast` | Must |
| Customer Journey Builder | `/features/journey-builder` | Must |
| WhatsApp Commerce | `/features/whatsapp-commerce` | Should |
| Analytics & Sales Performance | `/features/analytics` | Should |

##### AC-3: Cross-linking to solutions and channels
- Each feature page links to the relevant solution pages and channel pages where the feature applies
- Related features are suggested at the bottom of each page

**Priority**: Must

---

# EPIC-006: Industries Pages

## Problem Statement
Industries are currently buried under "Products" with no dedicated landing pages, missing a major SEO and conversion opportunity.

---

### User Story: US-013 — Industry Landing Page Template

#### Parent
- **Epic**: EPIC-006 Industries Pages

#### Story
**As a** website visitor from a specific industry (Rachel the Retail CMO)
**I want to** see a dedicated industry page showing how Omnichat solves problems specific to my vertical
**So that** I see relevant case studies, metrics, and use cases that prove ROI for businesses like mine

#### Acceptance Criteria

##### AC-1: Industry page is vertical-specific
```gherkin
Scenario: Retail & Fashion industry page displays relevant content
  Given the visitor navigates to /en/industries/retail-fashion
  When the page loads
  Then the page shows: industry-specific hero, key pain points for retail brands, Omnichat solutions mapped to retail use cases, relevant case studies (e.g., Chow Sang Sang, Pandora), industry-specific metrics (e.g., "4.2x revenue"), and "Book a Demo" CTA
```

##### AC-2: Four industry pages available
| Page | URL Slug | Priority |
|------|----------|----------|
| Retail & Fashion | `/industries/retail-fashion` | Must |
| Beauty & Cosmetics | `/industries/beauty` | Must |
| Automotive & Real Estate | `/industries/automotive` | Should |
| Travel, Hospitality & Education | `/industries/travel` | Should |

##### AC-3: SEO optimised for industry keywords
- Each page has unique meta title and description targeting industry-specific keywords
- Article/FAQ structured data where applicable
- H1 includes the industry name

**Priority**: Must

---

# EPIC-007: Customer Social Proof

## Problem Statement
Omnichat has 160+ customer success stories but discovery is weak. A structured case study listing with filtering and enriched detail templates will drive conversions.

---

### User Story: US-014 — Case Studies Listing Page

#### Parent
- **Epic**: EPIC-007 Customer Social Proof

#### Story
**As a** website visitor (Claire the Content Marketer)
**I want to** browse all case studies with filtering by industry, channel, and feature
**So that** I can find relevant success stories to support my internal business case

#### Acceptance Criteria

##### AC-1: Case studies listing with filters
```gherkin
Scenario: Case studies page displays filterable list
  Given the visitor navigates to /en/customers/case-studies
  When the page loads
  Then case study cards are displayed in a grid layout
  And filter options are available for: Industry (Retail, Beauty, Automotive, Travel), Channel (WhatsApp, LINE, Instagram), Feature (Omni AI, Broadcast, Journey Builder)
  And selecting a filter updates results without page reload (client-side filtering or AJAX)
  And each card shows: brand photo, brand name, quote excerpt, key metric
```

##### AC-2: Pagination or infinite scroll
- Results are paginated or lazy-loaded when exceeding 12 items
- URL updates with filter state for shareability

**Priority**: Must

---

### User Story: US-015 — Case Study Detail Page

#### Parent
- **Epic**: EPIC-007 Customer Social Proof

#### Story
**As a** website visitor (Rachel the Retail CMO)
**I want to** read a detailed case study with the full customer story, challenge, solution, and results
**So that** I understand exactly how Omnichat was implemented and the ROI achieved

#### Acceptance Criteria

##### AC-1: Case study detail content
```gherkin
Scenario: Case study detail page shows complete customer story
  Given the visitor clicks on a case study card
  When the detail page loads
  Then the page includes: brand logo and hero image, company overview, challenge/problem statement, solution implemented, key results with metrics, customer quote with attribution, related case studies, and "Book a Demo" CTA
  And Article structured data (JSON-LD) is present in the page source
```

**Priority**: Must

---

### User Story: US-016 — Testimonials Wall of Love

#### Parent
- **Epic**: EPIC-007 Customer Social Proof

#### Story
**As a** website visitor (Fiona the Founder)
**I want to** see a curated wall of customer testimonials with quotes, names, and brand logos
**So that** I can see broad social proof from many brands in one place

#### Acceptance Criteria

##### AC-1: Testimonials page displays curated quotes
```gherkin
Scenario: Testimonials page renders a masonry grid of quotes
  Given the visitor navigates to /en/customers/testimonials
  When the page loads
  Then a masonry or grid layout displays customer testimonial cards
  And each card includes: customer quote, person name, role, company name, and company logo
  And the page includes a "Book a Demo" CTA
```

**Priority**: Could

---

# EPIC-008: Conversion & Lead Generation

## Problem Statement
The current site has fragmented pricing (4 separate quote pages, none in nav) and no dedicated demo booking landing page. Conversion paths are unclear.

## Hypothesis / Benefit Statement
**We believe** a unified pricing page, dedicated demo booking page, newsletter signup, and persistent CTAs
**will result in** a measurable increase in qualified leads
**We will know we have succeeded when** overall site demo conversion rate exceeds 3%

---

### User Story: US-017 — Book a Demo Landing Page

#### Parent
- **Epic**: EPIC-008 Conversion & Lead Generation

#### Story
**As a** website visitor who has decided to engage with sales
**I want to** fill out a demo request form with my details
**So that** the Omnichat sales team can schedule a personalized product demo

#### Acceptance Criteria

##### AC-1: Demo form renders and submits
```gherkin
Scenario: Book a Demo page displays HubSpot form
  Given the visitor navigates to /book-demo/
  When the page loads
  Then a demo request form is displayed (HubSpot-embedded)
  And required fields include: Name, Business Email, Company, Phone (optional), Industry, Number of Agents
  And UTM parameters from the URL are passed through to the form submission
  And upon successful submission, a thank-you confirmation is displayed inline
  And the lead is created/updated in HubSpot CRM
```

##### AC-2: Form validation
```gherkin
Scenario: Form validates on submit with inline errors
  Given the visitor is on the Book a Demo page
  When the visitor submits the form without filling in required fields
  Then inline validation errors appear on blur for each invalid field
  And the submit button remains enabled (validates on submit, scrolls to first error with focus)
  And email field validates format (rejects non-business domains optionally)
```

##### AC-3: UTM pass-through and consent
- All UTM parameters (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`) are captured and passed to HubSpot
- Form styled to match design system tokens
- Cookie consent must be granted before analytics tracking fires

**Priority**: Must

---

### User Story: US-018 — Pricing Page

#### Parent
- **Epic**: EPIC-008 Conversion & Lead Generation

#### Story
**As a** website visitor (Fiona the Founder)
**I want to** see clear pricing tiers with feature comparison on a single page
**So that** I can determine which plan fits my budget and needs before contacting sales

#### Acceptance Criteria

##### AC-1: Pricing page displays plan tiers
```gherkin
Scenario: Pricing page shows tiered plans
  Given the visitor navigates to /en/pricing
  When the page loads
  Then pricing tiers are displayed in a comparison format
  And each tier shows: plan name, price, included features, and CTA (Start Free Trial / Book a Demo / Contact Sales)
  And a feature comparison table allows side-by-side evaluation
  And the page is accessible directly from the primary navigation ("Pricing" in nav)
```

##### AC-2: SoftwareApplication structured data
- SoftwareApplication schema (JSON-LD) is present with pricing offers

**Priority**: Must

---

### User Story: US-019 — Newsletter Signup & Free Trial CTA

#### Parent
- **Epic**: EPIC-008 Conversion & Lead Generation

#### Story
**As a** website visitor (Claire the Content Marketer)
**I want to** subscribe to the Omnichat newsletter and see free trial options throughout the site
**So that** I can stay informed and try the platform before committing

#### Acceptance Criteria

##### AC-1: Newsletter signup component
```gherkin
Scenario: Newsletter signup form captures email
  Given the visitor sees a newsletter signup component (footer or resources page)
  When the visitor enters their email and submits
  Then the email is captured in HubSpot as a newsletter subscriber
  And a confirmation message is displayed inline
  And UTM parameters are passed through
```

##### AC-2: Free Trial CTA visibility
- "Free Trial" CTA appears as secondary button in header navigation and on the pricing page
- CTA links to the appropriate signup flow

**Priority**: Should (Newsletter), Must (Free Trial CTA)

---

# EPIC-009: Multilingual & Localisation

## Business Context
- **Portfolio Theme**: Asia-Wide Market Reach
- **Target Quarter**: Q2-Q3 2026

## Problem Statement
Omnichat serves 7 language/region markets across Asia. The current site has fragmented language versions with inconsistent URL patterns and no persistent language switcher.

## Hypothesis / Benefit Statement
**We believe** a fully localised website across 7 language/region variants with proper hreflang tags and per-region content independence
**will result in** increased organic traffic from non-English markets and higher demo conversion in key markets
**We will know we have succeeded when** organic traffic from non-English markets increases by 40%

## Success Metrics
| Metric | Current Baseline | Target | Measurement Method |
|--------|-----------------|--------|-------------------|
| Organic traffic (non-English) | TBD | +40% | GA4 |
| Bounce rate (non-English) | TBD | -20% | GA4 |
| hreflang validation errors | TBD | 0 | Google Search Console |

## Scope
### In Scope — All 7 Languages
| # | Locale Code | Language | Region | URL Prefix | Status |
|---|------------|----------|--------|-----------|--------|
| 1 | en | English | Global | /en/ (default) | In scope |
| 2 | zh-HK | Traditional Chinese | Hong Kong | /zh-hk/ | In scope |
| 3 | zh-TW | Traditional Chinese | Taiwan | /zh-tw/ | In scope |
| 4 | zh-CN | Simplified Chinese | Mainland China | /zh-cn/ | In scope |
| 5 | en-HK | English | Hong Kong | /en-hk/ | In scope |
| 6 | en-SG | English | Southeast Asia | /en-sea/ | In scope |
| 7 | ja | Japanese | Japan | /ja/ | **In scope** (fully included — not optional) |

> **Note:** Japanese (JA) is fully in scope for v1.0 across all 33 pages. The former Section 16 (Optional Add-ons / Japan) from earlier specification drafts has been deleted. Japanese receives the same treatment as all other locales.

---

### User Story: US-020 — Multilingual URL Structure & Routing

#### Parent
- **Epic**: EPIC-009 Multilingual & Localisation

#### Story
**As a** visitor from Taiwan
**I want to** access the website in Traditional Chinese at a localised URL
**So that** I can read content in my language and see region-relevant information

#### Acceptance Criteria

##### AC-1: Localised URLs serve correct language content
```gherkin
Scenario Outline: All locale prefixes serve localised content
  Given the visitor navigates to /<locale>/
  When the page loads
  Then the page content is displayed in the correct language
  And the HTML lang attribute is set to "<lang_tag>"
  And the language switcher highlights the active language

  Examples:
    | locale | lang_tag | Language |
    | en     | en       | English (Global - default) |
    | zh-hk  | zh-HK    | Traditional Chinese (Hong Kong) |
    | zh-tw  | zh-TW    | Traditional Chinese (Taiwan) |
    | zh-cn  | zh-CN    | Simplified Chinese (Mainland China) |
    | en-hk  | en-HK    | English (Hong Kong) |
    | en-sea | en-SG    | English (Southeast Asia) |
    | ja     | ja       | Japanese (Japan) |
```

##### AC-2: Default locale and invalid locale handling
```gherkin
Scenario: Root URL serves English as default
  Given the visitor navigates to /
  When the page loads
  Then the page content is displayed in English
  And the x-default hreflang tag points to this version

Scenario: Non-existent locale returns 404
  Given the visitor navigates to /fr/
  Then a localised 404 error page is returned in English with navigation to correct languages
```

##### AC-3: Performance
- Server-side locale routing adds < 50ms latency
- Clean, lowercase, hyphenated URL structure per locale

**Priority**: Must

---

### User Story: US-021 — hreflang Tags & Language Switcher

#### Parent
- **Epic**: EPIC-009 Multilingual & Localisation

#### Story
**As the** Omnichat SEO team
**I want to** have correct bidirectional hreflang tags on every page and a persistent language switcher
**So that** search engines serve the correct regional version and visitors can switch languages seamlessly

#### Acceptance Criteria

##### AC-1: hreflang tags on every page
```gherkin
Scenario: hreflang tags are present and bidirectional
  Given any page on the website is loaded (e.g., /zh-hk/solutions/customer-service)
  When the HTML head is inspected
  Then 8 hreflang link elements are present (7 locales + x-default)
  And all href values use absolute URLs with HTTPS
  And all 7 language versions mutually reference each other (bidirectional)
  And no orphan hreflang references exist
```

##### AC-2: XML sitemaps include hreflang
```gherkin
Scenario: Per-language XML sitemaps with hreflang annotations
  Given the sitemap index at /sitemap-index.xml is accessed
  When the sitemaps are parsed
  Then 7 locale-specific sitemaps exist (e.g., /sitemap-en.xml, /sitemap-zh-hk.xml)
  And each URL entry includes xhtml:link elements for all alternate language versions
```

##### AC-3: Language switcher
```gherkin
Scenario: Language switcher navigates to localised equivalent page
  Given the visitor is on /en/solutions/customer-service
  When the visitor opens the language switcher and clicks "Traditional Chinese"
  Then the visitor is redirected to /zh-hk/solutions/customer-service
  And if the target page does not exist, the visitor is redirected to the locale homepage with a notification
```

##### AC-4: Language switcher accessibility
```gherkin
Scenario: Language switcher is keyboard navigable
  Given the visitor focuses on the language switcher and presses Enter
  Then the dropdown opens
  And Arrow keys navigate through language options
  And Enter selects the focused language
  And Escape closes the dropdown, returning focus to the trigger
```

**Priority**: Must

---

### User Story: US-022 — Per-Region Content & CJK Typography

#### Parent
- **Epic**: EPIC-009 Multilingual & Localisation

#### Story
**As the** Omnichat content team
**I want to** manage content independently per language/region with appropriate CJK typography
**So that** each market has region-specific case studies, channel emphasis, and optimised reading experience

#### Acceptance Criteria

##### AC-1: Per-locale content independence
```gherkin
Scenario: Each locale has an independent content tree
  Given the CMS admin is editing the Solutions page
  When the admin switches to the ZH-TW locale
  Then a fully independent content version for ZH-TW is displayed
  And changes to ZH-TW do not affect EN, ZH-HK, or any other locale
```

##### AC-2: Region-specific content
| Locale | Channel Emphasis | Currency | Example Case Studies |
|--------|-----------------|----------|---------------------|
| EN (Global) | WhatsApp, Instagram | USD | Chow Sang Sang, Pandora, Watson's |
| ZH-HK | WhatsApp, Instagram | HKD | HK-specific brands |
| ZH-TW | LINE, Instagram | TWD | Taiwan retail brands |
| ZH-CN | WeChat, TikTok | CNY | Mainland brands |
| JA | LINE, Instagram | JPY | Japan retail brands |

##### AC-3: CJK typography overrides
- CJK line height: 1.8-2.0x (vs 1.5-1.6x for Latin) applied via `lang` attribute selectors
- Font stacks: `Noto Sans TC` for Traditional Chinese, `Noto Sans SC` for Simplified Chinese, CJK system fonts for Japanese
- `text-transform: uppercase` never applied to CJK content
- Full-width punctuation for Chinese and Japanese
- Date/number formatting matches locale (DD/MM/YYYY for HK, etc.)

**Priority**: Must

---

# EPIC-010: SEO & Data Tagging

## Problem Statement
The website needs comprehensive technical SEO, GA4/GTM analytics, consent management, and 301 redirect mapping to preserve search equity during migration. Competitive benchmarking against SleekFlow, WATI, and Respond.io (days 5-6 of the 11-day discovery plan) informs SEO keyword strategy and content differentiation.

## Discovery Alignment
The 11-day discovery plan (specification.md Section 3.3) includes competitive benchmarking on days 5-6 covering 3 competitors: **SleekFlow**, **WATI**, and **Respond.io**. SEO-only competitor pages (`/sleekflow-alternative/`, `/wati-alternative/`, `/respond-io-alternative/`) are preserved from the existing site but not linked in primary navigation.

---

### User Story: US-023 — Technical SEO Implementation

#### Parent
- **Epic**: EPIC-010 SEO & Data Tagging

#### Story
**As the** Omnichat marketing team
**I want to** have comprehensive technical SEO implemented across all pages
**So that** the website ranks well in search engines and preserves existing SEO equity

#### Acceptance Criteria

##### AC-1: SEO meta tags on all pages
```gherkin
Scenario: All pages have proper SEO meta tags
  Given any page on the website is loaded
  When the HTML source is inspected
  Then unique meta title (50-60 chars) and meta description (120-155 chars) are present
  And Open Graph tags (og:title, og:description, og:image, og:locale) are present
  And Twitter Card tags are present
  And a canonical URL is set correctly
  And one H1 per page with logical heading hierarchy
```

##### AC-2: Structured data markup
```gherkin
Scenario: Structured data is present on relevant pages
  Given relevant pages are loaded
  When the page source is inspected
  Then Organization schema is present on all pages
  And BreadcrumbList schema is on all interior pages
  And Article/BlogPosting schema is on blog/case study pages
  And SoftwareApplication schema is on the pricing page
  And FAQ schema is on pages with FAQ accordions
```

##### AC-3: XML sitemaps and robots.txt
- Dynamic XML sitemaps per language auto-generated
- `robots.txt` correctly configured (allows crawling of public pages, blocks CMS admin)
- Custom 404 page with navigation
- Clean URL structure: lowercase, hyphenated, max 3 levels deep

##### AC-4: 301 redirect mapping
```gherkin
Scenario: Old URLs redirect to new URL structure
  Given a visitor accesses an old URL (e.g., /clients/type/retail/)
  When the server processes the request
  Then a 301 permanent redirect is returned to the new equivalent URL
  And no redirect chains exceed 2 hops
  And redirect map is monitored for 3 months post-migration
```

**Priority**: Must

---

### User Story: US-024 — GA4/GTM Implementation & Consent Management

#### Parent
- **Epic**: EPIC-010 SEO & Data Tagging

#### Story
**As a** marketing team member (Rachel the Retail CMO)
**I want to** have GA4 event tracking via GTM with proper consent management
**So that** I can measure website effectiveness while respecting user privacy

#### Acceptance Criteria

##### AC-1: Event taxonomy implemented
```gherkin
Scenario: Key user interactions are tracked in GA4
  Given GA4 is configured via GTM on all pages across all language versions
  When a visitor interacts with the website
  Then the following events are tracked (snake_case, object_action format):
    | Event | Trigger | Properties |
    | page_viewed | Every route change | page_title, page_language, page_path |
    | form_submitted | Demo/newsletter submit | form_name, utm_source/medium/campaign |
    | cta_clicked | CTA button clicks | button_name, button_location |
    | scroll_depth | 25/50/75/100% | percent_scrolled |
    | language_switched | Language change | from_language, to_language |
  And all events fire via window.dataLayer as single source of truth
```

##### AC-2: Consent management
```gherkin
Scenario: Analytics scripts load only after consent
  Given the visitor has not yet granted cookie consent
  When the page loads
  Then only essential cookies are set
  And GA4 and HubSpot tracking scripts do not load
  When the visitor grants analytics consent
  Then GA4 and GTM scripts load and begin tracking
  And GTM Consent Mode v2 is active with three tiers: full consent, analytics only, essential only
```

##### AC-3: SPA tracking
- Virtual page views fire on Next.js route changes
- DataLayer resets between navigations
- Cross-domain tracking between omnichat.ai and blog.omnichat.ai configured

##### AC-4: Performance constraint
- Third-party tags must not add > 100ms to INP or > 200ms to LCP
- GA4 respects vendor limits: max 25 custom params/event, 500 distinct events

**Priority**: Must

---

# EPIC-011: CMS & Content Management

## Business Context
- **Portfolio Theme**: Operational Efficiency & Content Velocity
- **Target Quarter**: Q2-Q3 2026
- **Investment Category**: Core Infrastructure

## Problem Statement
Omnichat needs a custom headless CMS that enables non-technical staff to create, read, update, delete, preview, schedule, and publish content across 33 widget types and 7 language versions (including Japanese), with maker-checker approval workflow, role-based access control, and full audit logging.

## Hypothesis / Benefit Statement
**We believe** a purpose-built CMS with maker-checker workflow, per-language content management, and visual editing
**will result in** content team autonomy, faster time-to-publish, and reduced developer dependency
**We will know we have succeeded when** content editors can publish across all languages without developer intervention

## Success Metrics
| Metric | Current Baseline | Target | Measurement Method |
|--------|-----------------|--------|-------------------|
| Time to publish content update | Manual (hours) | < 15 min | CMS audit log |
| Content editor satisfaction | N/A | > 4/5 | Quarterly survey |
| Developer intervention for content | Frequent | < 1/month | Support tickets |

## Scope
### In Scope
- User authentication (login, lockout, password reset)
- Three-role RBAC (Super Admin, Admin, Normal User)
- Content CRUD with 33 widget types
- Maker-checker workflow (draft, pending, approved, rejected, published, scheduled)
- Content scheduling (publish and unpublish)
- Content preview with signed tokens
- Content versioning and rollback
- Media management (upload, variants, CDN delivery)
- Multilingual content management (7 locales)
- Audit logging (immutable, append-only)
- CMS dashboard and approval board
- Character limit enforcement

### Out of Scope
- Blog CMS (may use existing blog.omnichat.ai infrastructure)
- Machine translation integration (v1.1)
- Content locking (v1.1 recommended)

## Non-Functional Requirements (NFRs)
- **Performance**: CMS page load < 2s; API p95 < 300ms; media upload (10 MB) < 5s
- **Security**: JWT in httpOnly cookies; Argon2id password hashing; RBAC on every API endpoint
- **Accessibility**: CMS admin interface meets WCAG 2.2 AA
- **Reliability**: Autosave every 30s; unsaved changes warning on navigation

## Dependencies
- EPIC-009: Multilingual support requires CMS per-language content independence
- EPIC-010: SEO metadata managed through CMS
- EPIC-012: Security requirements apply to CMS

---

### User Story: US-025 — CMS User Authentication

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS user (Admin Amy)
**I want to** securely log in to the CMS with my credentials
**So that** only authorised users can access and manage website content

#### Acceptance Criteria

##### AC-1: Login flow
```gherkin
Scenario: User logs in with valid credentials
  Given the user navigates to the CMS login page
  When the user enters a valid email and password
  And clicks "Sign In"
  Then a JWT access token is set in an httpOnly, Secure, SameSite=Strict cookie
  And the user is redirected to the CMS dashboard
  And a "login" event is recorded in the audit log with user ID, IP, and user agent
```

##### AC-2: Account lockout
```gherkin
Scenario: Account locks after 5 failed attempts
  Given the user has entered incorrect credentials 4 times
  When the user enters incorrect credentials a 5th time
  Then the account is locked for 15 minutes
  And the lockout is tracked per IP + username pair in Redis with TTL
  And a "lockout" event is recorded in the audit log
  And the user sees a message: "Account locked. Try again in 15 minutes."

Scenario: Lockout counter resets on successful login
  Given the user has 3 failed attempts
  When the user logs in successfully
  Then the failed attempt counter resets to 0
```

##### AC-3: Session management
- Session timeout after 60 minutes of inactivity (configurable)
- Sessions invalidated server-side on logout (Redis session store)
- Refresh token rotation for seamless session extension
- Rate limiting: 10 req/sec per IP on auth endpoints (429 with Retry-After header)

##### AC-4: Password security
- Passwords hashed with Argon2id (never stored in plaintext)
- Password reset via email with time-limited token

**Priority**: Must

---

### User Story: US-026 — CMS Role-Based Access Control (RBAC)

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Super Admin (Admin Amy)
**I want to** manage user accounts with role-based permissions and language/page scoping
**So that** I can control who can create, review, and publish content across different markets

#### Acceptance Criteria

##### AC-1: Three-role model enforced
```gherkin
Scenario: Super Admin creates users with appropriate roles
  Given the Super Admin is logged into the CMS
  When the Super Admin navigates to User Management
  Then three roles are available for assignment:
    | Role | Capabilities |
    | Super Admin | Full access including user management and system settings |
    | Admin | Content CRUD, publish, scheduling across all languages; no user/settings management |
    | Normal User | Create/edit drafts, submit for review; cannot publish or schedule |
```

##### AC-2: API-level enforcement
```gherkin
Scenario: Editor cannot publish content directly
  Given a user with Editor role attempts to call POST /api/content/:id/publish
  When the API processes the request
  Then a 403 Forbidden response is returned
  And the attempt is logged in the audit log as "access_denied"
```

##### AC-3: Language and page scoping
```gherkin
Scenario: Editor scoped to ZH-TW cannot edit EN content
  Given an Editor user has language scope limited to ZH-TW and ZH-HK
  When the Editor attempts to edit content for the EN locale
  Then a 403 Forbidden response is returned
  And the CMS UI only shows content for ZH-TW and ZH-HK locales
```

##### AC-4: Safety constraints
- The last active Super Admin cannot be deactivated
- Users cannot deactivate their own accounts
- UI hides (not just disables) elements the user cannot access

**Priority**: Must

---

### User Story: US-027 — Content CRUD Operations

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Editor (Editor Emma)
**I want to** create, edit, and save content using the CMS editor with real-time character limits
**So that** I can prepare content for review without needing developer help

#### Acceptance Criteria

##### AC-1: Content creation and editing
```gherkin
Scenario: Editor creates a draft for the homepage hero section
  Given the Editor navigates to the Page Editor for "Homepage"
  When the Editor selects the "Hero" section and the "ZH-TW" locale
  Then editable fields are displayed: headline (text, 80 chars), subheadline (textarea, 300 chars), CTA text (text, 80 chars), CTA URL (url), background image (image picker)
  And each field shows a real-time character counter (e.g., "42 / 80 chars")
  And at 80% of limit the counter turns amber; at 100% the counter turns red
```

##### AC-2: Autosave
```gherkin
Scenario: Draft content autosaves every 30 seconds
  Given the Editor is editing a content field
  When 30 seconds elapse since the last change (debounced)
  Then the draft is saved automatically
  And a "Saving..." then "Saved" indicator is displayed
  And navigating away with unsaved changes triggers a confirmation dialog
```

##### AC-3: Field validation
- Submit for Review is blocked if any field exceeds its character limit
- URL fields validated for correct format
- Image fields must reference a valid media item
- All input validated server-side (client-side is UX convenience only)

##### AC-4: Content schema
- Fields defined via schema (YAML/JSON) per page/section — not hardcoded in UI
- Field types supported: text, textarea, rich_text, image, url, number
- Rich text sanitised via allowlist-based HTML sanitisation (DOMPurify or equivalent)

**Priority**: Must

---

### User Story: US-028 — Content Workflow (Submit, Approve, Reject, Rollback)

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Editor (Editor Emma)
**I want to** submit my content for review and have it approved or rejected through a maker-checker workflow
**So that** all published content is quality-checked by a second person before going live

#### Acceptance Criteria

##### AC-1: Submit for review
```gherkin
Scenario: Editor submits content for review
  Given the Editor has a draft with all fields within character limits
  When the Editor clicks "Submit for Review"
  Then the content status changes from "draft" to "pending"
  And the maker_id is recorded as the current user
  And a "submitted" audit log entry is created
  And email notification is sent to reviewers with access to this language
```

##### AC-2: Maker-checker separation (Critical)
```gherkin
Scenario: Submitter cannot approve their own content
  Given Editor Emma submitted content for review (maker_id = Emma)
  When Editor Emma (now acting as reviewer) attempts to approve the same content
  Then the API rejects the request with error code SELF_APPROVAL_NOT_ALLOWED
  And a different reviewer must approve the content

Scenario: Different reviewer approves content
  Given Editor Emma submitted content (maker_id = Emma)
  When Reviewer Admin Amy approves the content (checker_id = Amy)
  Then the content status changes from "pending" to "approved"
  And both maker_id and checker_id are recorded
  And an "approved" audit log entry is created
```

##### AC-3: Rejection with mandatory comment
```gherkin
Scenario: Reviewer rejects content with comment
  Given a reviewer is viewing pending content on the Approval Board
  When the reviewer clicks "Reject"
  Then a comment field is displayed and required
  When the reviewer enters a rejection reason and confirms
  Then the content status changes from "pending" to "rejected"
  And the rejection comment and reviewer identity are preserved
  And the original editor is notified via email
  And the editor can edit and re-submit (rejected -> pending)
```

##### AC-4: State machine integrity
- Valid transitions enforced at API level:
  - `draft -> pending` (Submit)
  - `rejected -> pending` (Re-submit)
  - `pending -> approved` (Approve)
  - `pending -> rejected` (Reject, requires comment)
  - `approved -> published` (Publish)
  - `approved -> scheduled` (Schedule)
  - `scheduled -> published` (System, automated)
  - `scheduled -> draft` (Cancel schedule)
  - `published -> draft` (Rollback, creates new draft from published version)
- All invalid transitions return 400 Bad Request

##### AC-5: Rollback
```gherkin
Scenario: Admin rolls back published content
  Given published content needs to be reverted
  When the Admin clicks "Rollback" on a published item
  Then a new draft is created from a selected historical version
  And the currently published version remains live until the new draft is published
  And a "rollback" audit log entry is created
```

##### AC-6: Section-level batch operations
- Batch submit, approve, reject, and publish supported at the section level:
  - `POST /api/content/:pageId/:sectionId/submit?lang=zh-TW`
  - `POST /api/content/:pageId/:sectionId/approve?lang=zh-TW`
- Bulk reject requires a shared rejection comment
- Each item logged as a separate audit entry

**Priority**: Must

---

### User Story: US-029 — Content Scheduling

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Admin (Admin Amy)
**I want to** schedule approved content to publish and unpublish at specific dates and times
**So that** I can prepare campaigns in advance and manage time-sensitive content

#### Acceptance Criteria

##### AC-1: Schedule publish
```gherkin
Scenario: Admin schedules approved content for future publication
  Given the Admin has content in "approved" status
  When the Admin sets a publish date/time (e.g., 2026-04-01 09:00 HKT)
  Then the content status changes to "scheduled"
  And a scheduled badge (amber / color-warning) is displayed
  And the scheduled item is visible on the Approval Board
```

##### AC-2: Automated publish
```gherkin
Scenario: Scheduled content publishes automatically
  Given content is scheduled for 2026-04-01 09:00 HKT
  When the background job runs (every 60 seconds)
  And the current time is >= 2026-04-01 09:00 HKT
  Then the content is published automatically
  And a "published" audit log entry is created with "system" as the actor
```

##### AC-3: Cancel schedule
```gherkin
Scenario: Admin cancels a scheduled publish
  Given content is in "scheduled" status
  When the Admin clicks "Cancel Schedule"
  Then the content status returns to "draft" (editable)
  And a "schedule_cancelled" audit log entry is created
```

##### AC-4: Timezone handling
- Date/time picker defaults to HKT (UTC+8) and is timezone-aware
- Both publish and unpublish (expiry) scheduling supported

**Priority**: Must

---

### User Story: US-030 — Content Preview

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Editor (Editor Emma)
**I want to** preview draft content as it will appear on the live website before publishing
**So that** I can verify formatting, layout, and content accuracy

#### Acceptance Criteria

##### AC-1: Preview button opens new tab
```gherkin
Scenario: Editor previews draft content
  Given the Editor is editing draft content for the ZH-TW homepage
  When the Editor clicks "Preview"
  Then a new browser tab opens with the preview URL
  And the preview shows the ZH-TW homepage with draft (unpublished) content
  And the preview URL includes a signed JWT token scoped to this page + language
```

##### AC-2: Preview token security
- Preview tokens are short-lived (15-minute expiry)
- Tokens scoped to specific page + language combination
- Expired or invalid tokens return 401
- Preview endpoint: `GET /api/preview/content/:pageId/:lang?token=xxx`

##### AC-3: Multilingual preview
- Each language can be previewed independently
- Preview URL includes the `lang` parameter

**Priority**: Must

---

### User Story: US-031 — Media Management

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Editor (Editor Emma)
**I want to** upload, browse, and manage images and media assets through the CMS
**So that** I can add visual content to pages without developer assistance

#### Acceptance Criteria

##### AC-1: Media upload pipeline
```gherkin
Scenario: Editor uploads an image
  Given the Editor opens the Media Library
  When the Editor uploads a JPG image (under 10 MB)
  Then the system validates the MIME type (not just extension) and file size
  And a unique filename (UUID-based) is generated, preserving the original filename in metadata
  And responsive variants are generated: thumbnail (200px), medium (800px), original
  And WebP/AVIF variants are auto-generated for supported formats
  And the image is uploaded to CDN storage
  And an "uploaded" audit log entry is created
```

##### AC-2: Alt text required
```gherkin
Scenario: Alt text is mandatory for image uploads
  Given the Editor is uploading an image
  When the Editor attempts to save without providing alt text
  Then validation blocks the save with a message: "Alt text is required for accessibility"
```

##### AC-3: Referential integrity
```gherkin
Scenario: Media deletion blocked when in use
  Given an image is referenced by the homepage hero section
  When the Editor attempts to delete the image
  Then the deletion is blocked with a message showing which content items reference this asset
```

##### AC-4: Supported formats and limits
- Supported: JPG, PNG, WebP, SVG, GIF (per spec Section 6.9)
- Max file size: 10 MB
- CDN delivery only; CMS never serves binary media directly

**Priority**: Must

---

### User Story: US-032 — CMS Multilingual Content Management

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Admin (Admin Amy)
**I want to** manage content for all 7 languages within the CMS with independent content trees and progress tracking
**So that** I can efficiently maintain the website across all markets

#### Acceptance Criteria

##### AC-1: Locale selector in editor
```gherkin
Scenario: Admin switches between locales in the CMS editor
  Given the Admin is editing a page in the CMS
  When the Admin clicks the locale selector
  Then all 7 locales are listed: EN, ZH-HK, ZH-TW, ZH-CN, EN-HK, EN-SEA, JA
  And switching locale loads independent content for that locale
  And changes to one locale never affect another locale
```

##### AC-2: Content status tracking per locale
```gherkin
Scenario: Dashboard shows content completion per locale
  Given the Admin views the CMS dashboard
  Then language progress bars are displayed showing completion percentage per locale
  And pages with "Not Created" locales are visually flagged for attention
  And staleness tracking flags target languages when source language updates
```

##### AC-3: Copy between locales
```gherkin
Scenario: Admin copies EN content to ZH-HK as a starting point
  Given the Admin is editing the EN version of a page
  When the Admin selects "Copy to ZH-HK"
  Then a new ZH-HK draft is created with EN content pre-populated
  And the draft is clearly labelled and editable independently
  And the original EN version is not modified
  And machine-translated content (if applicable) is marked "Machine translated - review required"
```

##### AC-4: Independent publish per locale
- Each locale can be published independently without affecting other locales
- Language scoping ensures editors only see/edit locales they have access to

**Priority**: Must

---

### User Story: US-033 — Content Versioning & Rollback

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Admin (Admin Amy)
**I want to** view version history and roll back to any of the last 10 published versions
**So that** I can recover from publishing errors without data loss

#### Acceptance Criteria

##### AC-1: Version history
```gherkin
Scenario: Admin views version history for a content item
  Given the Admin navigates to a content item's version history
  Then the last 10 published versions are listed with: version number, published_by, published_at, and value preview
  And the Admin can view a diff between any two versions
```

##### AC-2: Rollback creates new draft
```gherkin
Scenario: Admin rolls back to a previous version
  Given the Admin selects version 3 from the history
  When the Admin clicks "Restore this version"
  Then a new draft is created with the content from version 3
  And the currently published version remains live
  And the new draft follows the normal workflow (submit, approve, publish)
```

##### AC-3: Version incrementing
- Version number increments on every publish (not every save)
- Versions stored in a separate `content_versions` table (append-only)
- Minimum 10 versions retained per content item

**Priority**: Must

---

### User Story: US-034 — Audit Logging

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Super Admin (Admin Amy)
**I want to** view a comprehensive, immutable audit log of all CMS actions
**So that** I can track who did what, when, for compliance and troubleshooting

#### Acceptance Criteria

##### AC-1: All actions logged
```gherkin
Scenario: Audit log captures all CMS actions
  Given any user performs an action in the CMS
  Then an audit log entry is created with: user ID, action, timestamp, IP address, user agent, affected item (page/section/field), language, and detail
  And for content changes, both old and new values are stored for diff viewing
```

##### AC-2: Actions covered
| Category | Actions |
|----------|---------|
| Auth | login, logout, failed_login, lockout |
| Content | created, updated, submitted, approved, rejected, published, unpublished, scheduled |
| Media | uploaded, deleted, metadata_updated |
| Users | user_created, user_edited, user_deactivated, password_reset |
| Settings | settings_changed |

##### AC-3: Immutability and querying
```gherkin
Scenario: Audit log is immutable and searchable
  Given the Super Admin navigates to the Audit Log page
  Then audit entries are displayed in reverse chronological order with pagination (cursor-based)
  And the Admin can filter by: user, action type, date range, page, and language
  And no UPDATE or DELETE operations are permitted on audit log records
  And query for 1-year range completes within 500ms with pagination
```

##### AC-4: Retention and export
- Full-detail records retained for 2 years; user IDs pseudonymised after 2 years
- CSV export available for filtered date ranges (Admin/Super Admin only)

**Priority**: Must

---

### User Story: US-035 — CMS Dashboard & Approval Board

#### Parent
- **Epic**: EPIC-011 CMS & Content Management

#### Story
**As a** CMS Admin (Admin Amy)
**I want to** see a dashboard overview and an approval board for pending content
**So that** I can quickly assess content status and process approvals efficiently

#### Acceptance Criteria

##### AC-1: Dashboard overview
```gherkin
Scenario: Dashboard displays key metrics and status
  Given the Admin logs into the CMS
  When the dashboard loads
  Then the following are displayed:
    - Content items by status (draft, pending, scheduled, published) as counts or chart
    - Language completion progress bars for all 7 locales
    - Recent activity feed (last 10 audit log entries)
    - Scheduled items due in the next 7 days
    - Environment indicator banner (Development / Staging / Production)
```

##### AC-2: Approval board
```gherkin
Scenario: Approval board lists all pending items for review
  Given a Reviewer navigates to the Approval Board
  Then all content items in "pending" status are listed, filtered to the reviewer's language scope
  And each item shows: page, section, field, language, submitted_by, submitted_at, and preview link
  And the Reviewer can approve, reject (with comment), or preview each item
  And bulk approve and bulk reject actions are available
  And bulk reject requires a shared rejection comment
```

##### AC-3: Loading, error, and empty states
- All data-fetching views handle: loading (skeleton placeholders), success (content), error (message + retry), and empty (friendly message + CTA)

**Priority**: Must

---

# EPIC-012: Security, Performance & Accessibility

## Problem Statement
The website must meet enterprise-grade security standards, pass Core Web Vitals for SEO ranking, and comply with WCAG 2.2 AA accessibility standards.

---

### User Story: US-036 — OWASP Top 10 Mitigations

#### Parent
- **Epic**: EPIC-012 Security, Performance & Accessibility

#### Story
**As a** Tech Lead (Tom the Tech Lead)
**I want to** ensure the website and CMS mitigate all OWASP Top 10 vulnerabilities
**So that** the platform meets enterprise security standards and protects customer data

#### Acceptance Criteria

##### AC-1: Broken access control (A01)
- RBAC enforced at API layer on every request (not just UI)
- Maker-checker separation enforced at API level
- Language and page-group scoping enforced server-side

##### AC-2: Cryptographic failures (A02)
- AES-256 encryption at rest (database, backups)
- TLS 1.2+ in transit for all communication
- Argon2id for password hashing
- Secrets managed via environment variables from secrets manager

##### AC-3: Injection (A03)
- Parameterised queries exclusively (never concatenate user input into SQL)
- Schema validation (Zod/Joi) on all API inputs
- Allowlist-based HTML sanitisation for rich text

##### AC-4: Security headers
| Header | Value |
|--------|-------|
| Content-Security-Policy | Strict allowlist; no unsafe-inline/unsafe-eval |
| X-Content-Type-Options | nosniff |
| X-Frame-Options | DENY |
| Referrer-Policy | strict-origin-when-cross-origin |
| Permissions-Policy | Disable unused browser features |
| Strict-Transport-Security | max-age=31536000; includeSubDomains; preload |

##### AC-5: Dependency scanning
- Snyk/Dependabot in CI/CD pipeline; builds blocked on critical/high CVEs
- Lockfile-only installs (`npm ci`) for reproducible builds
- SRI attributes on all third-party scripts

**Priority**: Must

---

### User Story: US-037 — WCAG 2.2 AA Accessibility Compliance

#### Parent
- **Epic**: EPIC-012 Security, Performance & Accessibility

#### Story
**As a** website visitor with accessibility needs
**I want to** use the website effectively with assistive technologies
**So that** I can access all content and functionality regardless of ability

#### Acceptance Criteria

##### AC-1: Colour contrast and visual requirements
- Normal text: 4.5:1 contrast ratio minimum
- Large text: 3:1 contrast ratio minimum
- Touch targets: 44x44px minimum, 48x48px recommended
- Base font: 16px minimum
- Usable at 200% browser zoom

##### AC-2: Keyboard and screen reader
```gherkin
Scenario: All interactive elements are keyboard operable
  Given the visitor is using keyboard navigation
  When the visitor tabs through the page
  Then all interactive elements (links, buttons, forms, menus) receive focus in logical order
  And visible focus indicators are present on all focused elements
  And modals/drawers trap focus within the component and release on close
  And skip links are provided to bypass navigation
```

##### AC-3: Semantic HTML and ARIA
- Semantic HTML5 landmarks used (header, nav, main, footer, section, article)
- All form inputs have associated `<label>` elements
- `aria-live` regions used for dynamic status updates (e.g., form errors, save indicators)
- Image alt text provided for all meaningful images

##### AC-4: Motion preferences
```gherkin
Scenario: Animations respect prefers-reduced-motion
  Given the visitor has prefers-reduced-motion enabled
  When any page loads
  Then all animations are reduced to 0.2s duration (not eliminated entirely)
  And scroll-reveal animations are disabled
  And auto-playing carousels/marquees are paused
```

##### AC-5: Automated testing gate
- axe-core integrated in CI pipeline; builds fail on WCAG 2.2 AA violations
- eslint-plugin-jsx-a11y enforced
- Manual screen reader audits (VoiceOver, NVDA) conducted quarterly

**Priority**: Must

---

### User Story: US-038 — Core Web Vitals & Responsive Design

#### Parent
- **Epic**: EPIC-012 Security, Performance & Accessibility

#### Story
**As the** Omnichat marketing team
**I want to** ensure all pages pass Core Web Vitals and render correctly across all breakpoints
**So that** the website ranks well in Google search and provides a fast, consistent experience on all devices

#### Acceptance Criteria

##### AC-1: Core Web Vitals pass
```gherkin
Scenario: All pages meet Core Web Vitals thresholds
  Given any page is tested with Google PageSpeed Insights
  When the test completes (both mobile and desktop)
  Then LCP <= 2.5 seconds
  And INP <= 200ms
  And CLS <= 0.1
  And TTFB < 800ms
  And the overall Performance score >= 90
```

##### AC-2: Performance implementation
- Images: WebP/AVIF with JPEG/PNG fallback; `srcset` for responsive images; lazy-load below fold; explicit `width`/`height`
- Font loading: `font-display: swap`; preload critical fonts; `woff2` format
- CSS: inline critical above-the-fold CSS; code-split by route
- JavaScript: code-split by route; `defer`/`async` for non-critical scripts; bundle < 200KB JS gzipped
- Compression: Brotli preferred, Gzip fallback
- CDN: >95% cache hit rate target

##### AC-3: Responsive design across 7 breakpoints
```gherkin
Scenario: Pages render correctly across all breakpoints
  Given the visitor accesses any page
  When the viewport changes across breakpoints (xs: 320px, sm: 375px, md: 768px, lg: 1024px, xl: 1280px, 2xl: 1440px, 3xl: 1920px)
  Then layout adapts using CSS Grid and Flexbox (mobile-first min-width media queries)
  And the grid system uses: Mobile 1 column (16px gutter, 16px margin), Tablet 3 columns (20px gutter, 32px margin), Desktop 6 columns (24px gutter, 80px margin)
  And no horizontal scrolling occurs at any breakpoint
  And touch targets remain 44x44px minimum on mobile/tablet
  And container widths respect: narrow (768px), default (1280px), wide (1440px), full (100%)
```

##### AC-4: Cross-browser compatibility
- Tested on: Chrome (latest), Safari (latest), Firefox (latest), Edge (latest)
- Device testing: Desktop (macOS + Windows), Tablet (iPad), Mobile (iOS Safari, Android Chrome)
- CSS features (backdrop-filter, clamp, grid, container queries) degrade gracefully

##### AC-5: Lighthouse CI gate
- Lighthouse CI integrated in pipeline with CWV performance budgets
- Builds warned/blocked on regression below thresholds

**Priority**: Must

---

### User Story: US-039 — HTTPS, CSP & Data Privacy

#### Parent
- **Epic**: EPIC-012 Security, Performance & Accessibility

#### Story
**As a** Tech Lead (Tom the Tech Lead)
**I want to** ensure all traffic is encrypted, CSP policies are strict, and data privacy regulations are met
**So that** visitor data is protected and the site complies with PDPO and GDPR

#### Acceptance Criteria

##### AC-1: HTTPS enforcement
- HTTPS enforced across all surfaces (website, CMS, API)
- HSTS enabled with preload
- SSL Labs rating: A+

##### AC-2: Content Security Policy
```gherkin
Scenario: CSP blocks unauthorised script execution
  Given CSP headers are configured on all responses
  When an attacker attempts to inject an inline script
  Then the browser blocks the script execution
  And a CSP violation report is sent to the reporting endpoint
```
- `default-src 'self'`; specific origins allowlisted for GA4, GTM, HubSpot
- No `unsafe-inline` or `unsafe-eval`; nonces used where necessary
- `frame-ancestors 'none'`

##### AC-3: Cookie consent and data privacy
```gherkin
Scenario: Cookie consent banner displays on first visit
  Given a new visitor loads any page
  When the page renders
  Then a cookie consent banner appears with granular categories: Necessary (pre-checked, non-dismissible), Analytics, Marketing
  And defaults to necessary-only
  And GA4/HubSpot scripts load only after explicit analytics/marketing consent
```

##### AC-4: Patching SLA
| Severity | Patching SLA |
|----------|-------------|
| Actively exploited zero-day (CISA KEV) | 24-48 hours |
| Critical (CVSS 9.0+) | 72 hours |
| High (CVSS 7.0-8.9) | 7 days |
| Medium (CVSS 4.0-6.9) | 30 days |

**Priority**: Must

---

# EPIC-013: Observability & Incident Response

## Problem Statement
The platform needs structured logging, health checks, alerting, and uptime monitoring to ensure 99.9% availability and rapid incident response.

---

### User Story: US-040 — Structured Logging & Health Checks

#### Parent
- **Epic**: EPIC-013 Observability & Incident Response

#### Story
**As a** Tech Lead (Tom the Tech Lead)
**I want to** have structured JSON logging with correlation IDs and health check endpoints
**So that** I can diagnose issues quickly and ensure load balancers can detect unhealthy instances

#### Acceptance Criteria

##### AC-1: Structured logging
```gherkin
Scenario: All application logs use structured JSON format
  Given any API request is processed
  Then a log entry is emitted in JSON format with: level, timestamp, request_id (correlation ID), user_id (if authenticated), action, duration_ms
  And log levels are used correctly: debug (dev), info (operations), warn (recoverable), error (failures)
  And sensitive data (passwords, tokens, PII) is never logged
```

##### AC-2: Health check endpoint
```gherkin
Scenario: Health check returns system status
  Given the load balancer sends GET /api/health
  When the endpoint responds
  Then a 200 OK response is returned with: { status: "healthy", db: true, redis: true, cdn: true }
  And if any dependency is unhealthy, status is "degraded" with the failing component flagged
  And no authentication is required
```

##### AC-3: APM integration
- Datadog (or equivalent) monitors API p50/p95/p99 response times, error rates, and DB query performance

**Priority**: Must

---

### User Story: US-041 — Alerting & Uptime Monitoring

#### Parent
- **Epic**: EPIC-013 Observability & Incident Response

#### Story
**As a** Tech Lead (Tom the Tech Lead)
**I want to** have automated alerting based on severity tiers and continuous uptime monitoring
**So that** the team responds to incidents within SLA and maintains 99.9% availability

#### Acceptance Criteria

##### AC-1: Alert severity tiers
| Priority | Response Time | Resolution Time | Examples |
|----------|--------------|-----------------|---------|
| P1 Critical | 15 min | 4 hours | Site down, data breach |
| P2 Major | 30 min | 8 hours | Forms failing, language switching broken |
| P3 Medium | 4 hours | 3 business days | Widget not rendering |
| P4 Minor | 1 business day | 7 business days | Cosmetic issue |

##### AC-2: Alert triggers
- Auth failure spike (>10 failed logins in 5 minutes)
- API error rate > 1%
- Database pool exhaustion
- CDN origin error rate spike
- CMS API p95 response time > 300ms

##### AC-3: Uptime monitoring
```gherkin
Scenario: Synthetic health checks run continuously
  Given uptime monitoring is configured
  Then synthetic health checks run every 60 seconds from multiple geographic regions
  And the target uptime is 99.9% (measured monthly, excluding scheduled maintenance)
  And a status page is available for the client
```

##### AC-4: Incident response
- On-call rotation established
- Runbooks documented for common failure scenarios
- Blameless post-mortems conducted within 48 hours of P1/P2 incidents

**Priority**: Must

---

## Requirements Traceability Matrix (RTM)

| Epic | Stories | Spec Sections | Priority |
|------|---------|--------------|----------|
| EPIC-001: Homepage & Brand Experience | US-001 to US-004 | Spec 3.1, 3.3 | Must |
| EPIC-002: Global Navigation & IA | US-005 to US-007 | Spec 3.1 | Must |
| EPIC-003: Solutions Pages | US-008, US-009 | Spec 3.1 (Sitemap) | Must |
| EPIC-004: Platform & Channel Pages | US-010, US-011 | Spec 3.1 (Sitemap) | Must |
| EPIC-005: Features Pages | US-012 | Spec 3.1 (Sitemap) | Must |
| EPIC-006: Industries Pages | US-013 | Spec 3.1 (Sitemap) | Must |
| EPIC-007: Customer Social Proof | US-014 to US-016 | Spec 3.1 (Sitemap) | Must |
| EPIC-008: Conversion & Lead Generation | US-017 to US-019 | Spec 3.4, 3.6 | Must |
| EPIC-009: Multilingual & Localisation | US-020 to US-022 | Spec 3.4, 7 | Must |
| EPIC-010: SEO & Data Tagging | US-023, US-024 | Spec 8, 9 | Must |
| EPIC-011: CMS & Content Management | US-025 to US-035 | Spec 6, CMS BP | Must |
| EPIC-012: Security, Performance & Accessibility | US-036 to US-039 | Spec 4.5, 5, 11 | Must |
| EPIC-013: Observability & Incident Response | US-040, US-041 | Spec 12 | Must |

---

## Story Summary

| Story ID | Title | Epic | Priority | Points (Est.) |
|----------|-------|------|----------|---------------|
| US-001 | Hero Section with Brand Messaging & CTAs | EPIC-001 | Must | 8 |
| US-002 | Channel Marquee & Stats Bar | EPIC-001 | Should/Must | 5 |
| US-003 | Solutions Grid & Industries Grid | EPIC-001 | Must | 8 |
| US-004 | Case Studies, Integrations & Final CTA | EPIC-001 | Must | 8 |
| US-005 | Primary Navigation Bar | EPIC-002 | Must | 5 |
| US-006 | Mega Menu Dropdowns & Mobile Navigation | EPIC-002 | Must | 8 |
| US-007 | Breadcrumbs & Footer Navigation | EPIC-002 | Must | 5 |
| US-008 | Solutions Overview Page | EPIC-003 | Must | 5 |
| US-009 | Solution Detail Page Template (x4) | EPIC-003 | Must | 8 |
| US-010 | Platform Overview Page | EPIC-004 | Must | 5 |
| US-011 | Channel Detail Page Template (x7) | EPIC-004 | Must | 13 |
| US-012 | Feature Detail Page Template (x5) | EPIC-005 | Must | 13 |
| US-013 | Industry Landing Page Template (x4) | EPIC-006 | Must | 8 |
| US-014 | Case Studies Listing Page | EPIC-007 | Must | 5 |
| US-015 | Case Study Detail Page | EPIC-007 | Must | 5 |
| US-016 | Testimonials Wall of Love | EPIC-007 | Could | 3 |
| US-017 | Book a Demo Landing Page | EPIC-008 | Must | 5 |
| US-018 | Pricing Page | EPIC-008 | Must | 8 |
| US-019 | Newsletter Signup & Free Trial CTA | EPIC-008 | Should | 3 |
| US-020 | Multilingual URL Structure & Routing | EPIC-009 | Must | 8 |
| US-021 | hreflang Tags & Language Switcher | EPIC-009 | Must | 8 |
| US-022 | Per-Region Content & CJK Typography | EPIC-009 | Must | 13 |
| US-023 | Technical SEO Implementation | EPIC-010 | Must | 8 |
| US-024 | GA4/GTM Implementation & Consent Management | EPIC-010 | Must | 8 |
| US-025 | CMS User Authentication | EPIC-011 | Must | 5 |
| US-026 | CMS Role-Based Access Control (RBAC) | EPIC-011 | Must | 8 |
| US-027 | Content CRUD Operations | EPIC-011 | Must | 8 |
| US-028 | Content Workflow (Submit, Approve, Reject, Rollback) | EPIC-011 | Must | 13 |
| US-029 | Content Scheduling | EPIC-011 | Must | 5 |
| US-030 | Content Preview | EPIC-011 | Must | 5 |
| US-031 | Media Management | EPIC-011 | Must | 8 |
| US-032 | CMS Multilingual Content Management | EPIC-011 | Must | 8 |
| US-033 | Content Versioning & Rollback | EPIC-011 | Must | 5 |
| US-034 | Audit Logging | EPIC-011 | Must | 5 |
| US-035 | CMS Dashboard & Approval Board | EPIC-011 | Must | 8 |
| US-036 | OWASP Top 10 Mitigations | EPIC-012 | Must | 8 |
| US-037 | WCAG 2.2 AA Accessibility Compliance | EPIC-012 | Must | 8 |
| US-038 | Core Web Vitals & Responsive Design | EPIC-012 | Must | 8 |
| US-039 | HTTPS, CSP & Data Privacy | EPIC-012 | Must | 5 |
| US-040 | Structured Logging & Health Checks | EPIC-013 | Must | 5 |
| US-041 | Alerting & Uptime Monitoring | EPIC-013 | Must | 5 |

**Total: 41 stories across 13 epics**
**Total Estimated Points: ~285**

---

## Cross-Artefact Alignment Notes

### Language/Locale Set (Authoritative — 7 Languages)
All 7 languages are fully in scope for v1.0. Japanese is **not** optional — former Section 16 (Optional Add-ons / Japan) has been deleted from the specification.

| # | Locale Code | Language | URL Prefix | Status |
|---|------------|----------|-----------|--------|
| 1 | en | English (Global) | /en/ (default) | In scope |
| 2 | zh-HK | Traditional Chinese (Hong Kong) | /zh-hk/ | In scope |
| 3 | zh-TW | Traditional Chinese (Taiwan) | /zh-tw/ | In scope |
| 4 | zh-CN | Simplified Chinese (Mainland China) | /zh-cn/ | In scope |
| 5 | en-HK | English (Hong Kong) | /en-hk/ | In scope |
| 6 | en-SG | English (Southeast Asia) | /en-sea/ | In scope |
| 7 | ja | Japanese (Japan) | /ja/ | **In scope** |

### Role Model Alignment
| Epics Role | CMS Implementation | Mapping |
|-----------|-------------------|---------|
| Super Admin | Super Admin | Direct match |
| Admin | Admin | Direct match |
| Normal User | Draft, edit, submit for review | Granular permissions (CRUD, Maker, Checker) assigned per user |

### Page & Widget Count
- **33 page types** across all sections (specification.md Section 3.1)
- **33 widgets/components** available for CMS page building (specification.md Section 6.8)
- All 33 templates available in each of the 7 locales
- Total URLs: ~231 (33 pages x 7 locales)

### Grid System Alignment
| Breakpoint | Grid Columns | Column Gutter | Outer Margin |
|-----------|-------------|--------------|-------------|
| Mobile (375px) | 1 | 16px | 16px |
| Tablet (768px) | 3 | 20px | 32px |
| Desktop (1440px) | 6 | 24px | 80px |

### Discovery Plan Alignment (11 Days)
Per specification.md Section 3.3 — Standard Discovery (11 days):

| Day | Activity |
|-----|---------|
| 1 | Stakeholder interviews (2-3 sessions) — business, product, tech |
| 2 | User interviews (2-3 sessions x 60 min) — primary user segments |
| 3-4 | Heuristic evaluation of existing site against NNG's 10 Usability Heuristics |
| 5-6 | Competitive benchmarking — 3 competitors (SleekFlow, WATI, Respond.io) |
| 7 | Synthesis — affinity diagramming, pattern identification, insight clustering |
| 8-9 | Current-state journey mapping for 2 primary user types |
| 10 | Report writing, persona drafting |
| 11 | Presentation to stakeholders |

### Competitive Landscape
- **Benchmarked competitors**: SleekFlow, WATI, Respond.io
- SEO-only competitor pages preserved: `/sleekflow-alternative/`, `/wati-alternative/`, `/respond-io-alternative/`
- Competitor pages are not linked in primary navigation

### CMS Capabilities Alignment
CMS editors can perform the following across all **33 widgets** and all **7 languages** without developer intervention:
- **Create** — draft new content
- **Read** — view content in any status/locale
- **Update** — edit draft content with real-time character limits
- **Delete** — remove content items (with referential integrity checks)
- **Preview** — view draft content as it appears on the live site (signed JWT tokens, 15-min expiry)
- **Schedule** — set future publish/unpublish dates (HKT timezone)
- **Publish** — push approved content live (requires maker-checker approval)

---

*Document Version: 2.1 | Last Updated: 2026-03-17 | Source: specification.md v2.0 (with amendments)*
