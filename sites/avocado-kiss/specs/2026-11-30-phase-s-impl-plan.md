# Phase S — implementation plan (per repo)

Source of truth for *what*: `2026-11-30-phase-s-avocado-urban-polish-spec.md`. This file fixes *order and ownership*.
Execution: S1–S3, S6 inline by the main thread (CSS / one-line edits); S4 and S5 by two implementer subagents in parallel
(sonnet), one writer per file set. Migrations are written by implementers and applied by the main thread via Supabase MCP.
No commits by implementers; git-operator commits at the end.

## avocado.kiss (branch feat/phase-s)
1. S1 `components/RecipeArticle.module.css` — reorder media query `screen and (width<768px)` → `screen`; desktop excerpt margin 1.5rem.
2. S2 `app/page.tsx` drop `sub`; `MosaicCard` drop `description` prop, `.sub` CSS and its test (no other users).
3. S3 `components/HeroCarousel.module.css` ≥768: captionInner max-width 60rem, title clamp(2rem, 4vw, 3.75rem), gradient to 60%/90%.
4. S4 (implementer A): migration `0036_newsletter_popup_settings.sql`; `lib/newsletter-popup.ts` (+test);
   `components/NewsletterModal.tsx` (+css, +test); `NewsletterForm` props `idPrefix`/`onSubscribed`/`label` + subscribed flag;
   `CookieConsent` `data-cookie-banner`; mount in `app/layout.tsx`; site settings type/loader gets the two columns.

## web.admin (branch feat/phase-s)
1. S6 `features/ug-articles/ugArticleForm.ts` alt optional; `UgBlocksEditor.tsx` label «Alt text (optional)»; tests updated.
2. S4 (implementer A): `lib/avocadoSiteSettings.ts` two columns; Avocado footer edit page + form schema: toggle + days (1–365); tests.
3. S5 (implementer B): `lib/ugHome.ts` featured_mode read/save + auto preview (limit 1); `features/ug-home/UgHomePage.tsx`
   Auto/Manual control for «This week's read»; tests.

## urban.gardener (branch feat/phase-s)
1. S5 (implementer B): migration `0042_featured_mode.sql` (column + CHECK + `save_home_page` extension, grants as in 0040);
   `lib/home.ts` + types/mappers: auto featured = first of auto article query (limit AUTO_JOURNAL_COUNT+1), journal = rest;
   manual journal still deduped; tests.

## After implementers
Apply 0036/0042 (verify anon reads before/after, advisors) → layer reviewers → fixes → qa-runner ×3 → 390/1280 px check →
docs-writer → git-operator.
