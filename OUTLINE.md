# Bankruptcy Leaderboard v2 — Outline

**Product:** https://app.glade.ai/bankruptcy/leaderboard
**Goal:** One release that transforms the leaderboard into a firm + attorney-aware, historically-deep, SEO-indexed, consumer-facing platform with lead-gen built in and Glade as the intermediary.

> Visual references: see the HTML mockups alongside this doc
> — `01-leaderboard.html` · `02-firm-page.html` · `03-attorney-page.html`

---

## 1. Auth & accounts
- Separate lightweight signup with 2-factor auth
- Firm/profile creation gated by PACER-registered email: verified PACER email → auto-approved
- Non-PACER email → manual approval queue
- Not tied to existing Glade product auth

## 2. Law firm grouping
- Any signed-in user can create a firm (v1); PACER email drives auto-approval
- Firm fields: name, website, logo, address, primary contact
- Add attorneys via typeahead search; one attorney = one firm at a time
- Email notification to each attorney added, with link to confirm or dispute/leave
- Grouped attorneys disappear from the individual leaderboard — firm ranks in aggregate
- Firm rows expand to show member attorneys and their individual stats
  → see expandable firm row behavior in `01-leaderboard.html`

## 3. Attorney profiles & claim flow
- Every attorney on the leaderboard has a public profile (grouped or not)
- "Claim this profile" flow — PACER email verification + 2FA, then attorney controls their profile
- Claimed solo attorneys get a Verified badge
- Claim flow is a primary lead-gen surface for Glade
- Attorney can later create a firm from their claimed profile or join an existing one

## 4. Attorney detail page
- URL: `glade.ai/attorney/{slug}` — public, SEO-indexed, consumer-facing
- Content: name, firm (if grouped), current rank, trend chart, chapter breakdown, district footprint, volume over time
- "Claim this profile" CTA if unclaimed
- Share buttons, embeddable badge
  → see `03-attorney-page.html`

## 5. Firm landing page (consumer-facing)
- URL: `glade.ai/firm/{slug}` on main domain, server-rendered, SEO-indexed
- Consumer-facing by design — written and optimized for people searching "bankruptcy attorney [city]"
- Rankings + stats on the page, but the page sells the firm to consumers
- "Verified" = firm has created its profile
  → see `02-firm-page.html`

### Firm-customizable content
- Bio / about the firm
- Attorney bios and photos
- Practice areas, specialties
- External links (firm website, social, reviews)
- Office locations and hours
- Hero image / branding
- Custom CTAs

### Consumer contact — two tiers
- **Glade customers:** Glade's consultation scheduler embedded directly on their firm page (same UX as the Debt Relief Consultation booking flow)
- **Non-Glade customers:** contact form embedded on their page, routed through Glade
- Both flows are the upsell — claim your page → become a Glade customer → unlock embedded scheduling

### Other page elements
- Embeddable iframe badge (for firm websites)
- Static image badge (for email signatures), auto-updates with rank
- Social share buttons (LinkedIn, X) with pre-filled copy
- Market share within district/state

## 6. Lead intermediation (Glade as delivery vehicle)
- All consumer submissions — booking requests and contact-form submissions — flow through Glade
- Glade **passes the lead to the firm with attribution** ("delivered by Glade")
- Firms see the lead in a Glade-branded notification/inbox; consumers get a Glade-branded handoff
- Glade owns the relationship layer and the attribution data, even though the lead is forwarded

## 7. SEO landing pages — every meaningful slice
- Each filter combination gets its own indexable URL:
  - `/leaderboard/ohio`
  - `/leaderboard/chapter-13`
  - `/leaderboard/ohio/chapter-13`
  - `/leaderboard/district/ohio-northern`
  - `/leaderboard/2025`, `/leaderboard/2026-03` (period snapshots)
- Unique titles, meta descriptions, structured data per page
- All included in sitemap

## 8. Historical data
- Stop the monthly reset; retain all data going forward
- Backfill historical data as far back as available
- Time-range selector: MTD (default), YTD, by year, custom range
- Trend charts on attorney and firm detail pages
- Period snapshots become permanent indexable URLs after close

## 9. Filters: filing type
- Add Chapter filter: Ch 7, Ch 11, Ch 13, Subchapter V
- Add Debtor type filter: Individual, Joint
- Combine with existing Date / State / Court district filters
- All filter state in URL params (shareable, indexable)
- Default view: MTD
  → see new filter bar in `01-leaderboard.html`

## 10. Leaderboard UX
- Search by name — required; filter the leaderboard to find any attorney or firm instantly
- Rank change arrows on every row: ↑3 / ↓2 / NEW vs. prior period
- Market share column — each filer's % of total filings in that slice
- Rising filers view — secondary leaderboard ranked by period-over-period growth
- Compare view — side-by-side comparison of two attorneys or two firms
- Data freshness indicator ("data as of …") on every view
  → see all of these in `01-leaderboard.html`

## 11. Notifications
- Rank-change email alerts for claimed profiles
- New-lead notifications to firms when a consumer contacts them via Glade
- Opt-in preferences; weekly/monthly digest option

## 12. Year-end awards & artifacts
- Auto-generated "2026 Top Filer" badges and printable certificates
- Frozen at year-end, shareable forever
- Categories by chapter, state, district
- Embeddable alongside current-rank badges

## 13. Data integrity
- **Name disambiguation:** merge/split/alias tools for PACER name variants and same-name collisions
- **Opt-out / dispute process:** flow for removal or accuracy disputes; disputed records show a "data disputed" indicator
- **Filter out non-attorney filers:** trustees, debt relief mills, mass-filing entities — excluded from the leaderboard

## 14. Analytics (Glade internal only)
- Built early in the release, not bolted on later
- Internal-only dashboards — not customer-facing
- Track: page views per slice, claim conversion rate, firm creation, consumer lead submissions, booking conversions, embed impressions, SEO performance per slice, time-range filter usage

## 15. Admin tools (internal)
- Moderate firm review queue (non-PACER email signups)
- Merge / split / alias attorneys
- Flag, hide, or remove disputed records
- View/approve/deny claim requests
- Moderate lead intermediation flow
- Scrappy UI acceptable — must exist day one

## 16. Legal / ToS
- Terms of service for firm creators and claimed attorneys
- Public data-sources page explaining PACER origin and update cadence
- Clear legal basis for opt-out process

## Scope
- Single release
- **Out of scope:** multi-firm attorneys, paid tiers/featured placement, data export / public API, non-English locales, customer-facing analytics
