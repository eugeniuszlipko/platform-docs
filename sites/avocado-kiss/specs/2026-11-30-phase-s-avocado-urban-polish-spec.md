# Phase S — Avocado polish + Avocado newsletter popup + Urban «This week's read» Auto (agent spec)

Owner plan: `../plans/2026-11-30-phase-s-avocado-urban-polish.md`. Owner answers 2026-11-30: Urban featured = Auto/Manual, 1 card;
hero title = wider block only (no line clamp); Avocado popup = admin-controlled like Urban; popup copy = footer newsletter texts.

Level 3 (two migrations, three repos). Branch `feat/phase-s` in `avocado.kiss`, `urban.gardener`, `web.admin`; docs on `main` of `platform-docs`.
All repos were clean on `main` at planning (2026-11-30). Repos live in `/Users/mdr/Documents/Projects/workspace-one/`.

## S1 — Recipe excerpt under the image on all screens (avocado.kiss)
- `components/RecipeArticle.module.css`: the reorder block (`display: contents` on `.header`, `order` on `.excerpt`/`.content`/`.ratingSectionWrap`,
  added in 1987c67) is under `@media screen and (width < 768px)`. Change to `@media screen` (keep print untouched).
- Desktop excerpt spacing: `.excerpt` inside the reorder needs desktop `margin-top` (≈1.5rem) and keeps `--text-lg`; verify `.imageWrap` top margin
  still separates image from crumbs/meta. Check the ≥768px block does not set `display`/order that conflicts.
- Update the comment (it says «строго <768px»). Test: existing recipe tests must stay green; 390 px + 1280 px visual check.

## S2 — No description on the large mosaic card (avocado.kiss)
- `app/page.tsx`: drop `sub: true` from the `grid_large[0]` tile (and the `sub` field + description prop wiring if nothing else uses it).
  `MosaicCard` keeps the optional `description` prop (tests use it) unless unused everywhere — then remove prop, `.sub` CSS and its test.
- `home_slots.description` stays in the DB (banner still uses `description`).

## S3 — Hero title fits 2 lines (avocado.kiss)
- `components/HeroCarousel.module.css` ≥768px: `.captionInner max-width: 42rem` → ~60rem (tune), `.title font-size: clamp(2rem, 4.5vw, 4.5rem)`
  → max ≈3.75rem. Keep `text-wrap: balance`. No line clamp (owner). Gradient covers left 50% — make sure white text stays readable over the
  wider area (extend gradient stop if needed). Target: «The Art of Finding Inspiration in the Kitchen» = 2 lines at 1280 and 1440 widths.
- Mobile caption unchanged.

## S4 — Newsletter popup for Avocado (avocado.kiss, web.admin, migration)
Port of Urban Phase 7 (`urban.gardener/components/newsletter/NewsletterModal.tsx`, `lib/newsletter-popup.ts`, migration 0026, admin
`ug-static` settings).
- **Migration** `avocado.kiss/supabase/migrations/0036_newsletter_popup_settings.sql` (next free number; check): `site_settings` add
  `newsletter_popup_enabled boolean not null default true`, `newsletter_popup_days integer not null default 30` with CHECK 1–365 (mirror Urban 0026).
  anon already has table-level SELECT on `site_settings` (0016) — public settings, OK; confirm 0033 grants hygiene did not switch it to column grants
  (if it did, add column grants). Apply via `apply_migration` after the plan is approved; verify reads as anon before/after.
- **Site:** copy `lib/newsletter-popup.ts` (+ test) with keys `ak-newsletter` / `ak-newsletter-views`; port `NewsletterModal` (+ CSS module in
  Avocado tokens, no Urban leaf SVG; + test). Copy = `footer_settings.newsletter_eyebrow/title/text`; no title → do not mount. Fine print line as in Urban.
  Mount in `app/layout.tsx` from `fetchLayoutShellCached()` (`siteSettings` + `footer` already loaded there) when enabled.
- `components/NewsletterForm.tsx` currently takes no props: add `idPrefix`, `onSubscribed`, optional `label`, and the «subscribed» localStorage flag
  (Urban form writes it so popup never shows after subscribing from any form). Keep current block behaviour and tests.
- Avocado `CookieConsent`: add `data-cookie-banner` on the banner root (popup checks it and makes it inert-aware). Check selectors in the modal
  for Avocado DOM (`body > header/main/footer`, `#content` focus target — verify ids exist; skip-link target).
- Excluded paths: `/privacy`, `/terms`, `/preview/*` (Avocado has no `/contact` — keep the list honest).
- **Admin:** `web.admin/src/lib/avocadoSiteSettings.ts` add the two columns; `AvocadoFooterEditPage` + `avocadoFooterForm.ts` get «Show subscribe
  popup» toggle + «Once every N days» (zod 1–365), mirroring `ug-static/ugStaticForm.ts`. Tests for the form schema.
- Reviewers: `react-reviewer` (site + admin), `a11y-architect` (dialog), `security-auditor` (migration/grants), `database-reviewer` (migration).

## S5 — Urban «This week's read» Auto/Manual (urban.gardener, web.admin, migration)
- **Migration** `urban.gardener/supabase/migrations/0042_featured_mode.sql`: `pages.featured_mode text not null default 'manual'`, CHECK in
  ('auto','manual'), comment; extend `save_home_page` to accept `featured_mode` (missing key = unchanged, same as journal_mode in 0040). Keep
  `revoke … from public, anon` + grants. Default manual → no visible change on deploy. Check column grants pattern of 0040 for `pages`.
- **Site** `lib/home.ts`: today «Featured всегда ручной». In auto: featured = first row of the existing auto-article query (`published_at desc, id desc`,
  limit `AUTO_JOURNAL_COUNT + 1`); journal auto = the rest (still 6 because of +1). If featured auto and journal manual → existing `dedupeJournal`.
  Update `home.types`/mappers, `rowsToFeatured` path, tests (`lib/home*.test.ts`, `app/page.test.tsx`).
  Mind PostgREST: no new FKs (see memory «second FK breaks embeds»).
- **Admin** `web.admin/src/lib/ugHome.ts` + `features/ug-home/UgHomePage.tsx`: Auto/Manual control for the featured section like journal; Auto
  shows preview of the article the site will pick (reuse `fetchUgJournalAutoPreview` with limit 1); in Auto the slot editor is hidden/disabled
  but manual slots are kept in DB. Tests in `UgHomePage.test.tsx`.

## S6 — Optional alt text for image blocks in Urban articles (web.admin only)
Owner 2026-11-30: images added to posts must publish without alt text.
- Found: the only block is `web.admin/src/features/ug-articles/ugArticleForm.ts` image block `alt: z.string().trim().min(1, 'Alt text is required')`.
  → `alt: z.string()` (trim on save; '' allowed). `UgBlocksEditor.tsx` label «Alt text (optional)», placeholder hint that empty = decorative.
- No DB constraint (`save_article` passes `v->>'alt'` as is); site `lib/articles.mappers.ts` maps `alt: r.alt ?? ''` → `alt=""` (decorative). No site change.
- Avocado post editor has no alt requirement (checked). Out of scope (owner can extend): Urban product photo alt (`ugProductForm.ts` superRefine
  for published products) and About story photo alt (`ugStaticForm.ts`).
- Tests: update/extend `ugArticleForm` schema tests (empty alt valid; image path still required).

## Verification
- `build` + `lint` + `test` in avocado.kiss, urban.gardener, web.admin (`qa-runner`); 390 px and 1280 px check of recipe, home (Avocado), popup,
  Urban home; e2e only if asked.
- Migrations: verify anon reads before/after, advisors clean.

## Docs at the end
`platform-docs/sites/avocado-kiss.md` and `urban-gardener.md` decision logs; Avocado/Urban schema docs for new columns; Avocado phase-x-checklist
lines (popup, featured mode); owner plan status.
