# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm install      # Install dependencies
pnpm dev          # Start dev server (http://localhost:3000)
pnpm build        # Production build (outputs to /dist)
pnpm preview      # Preview production build
pnpm lint         # Run ESLint
```

No test suite is configured.

## Architecture

React 18 + TypeScript SPA built with Vite, styled with Tailwind CSS, deployed to Azion edge platform.

### Key Files

- `src/App.tsx` — Root component: wraps everything in `<Router>` and `<LanguageProvider>`, defines all routes, passes the WhatsApp contact URL down as a prop
- `src/contexts/LanguageContext.tsx` — Global bilingual state (English/Portuguese); all user-visible strings come from `src/utils/translations.ts` via this context
- `src/utils/calculators.ts` — Pure functions: BMR → TDEE → Macros calculation chain used by the macro calculator page

### Routing

Six client-side routes via React Router v6:

| Path | Page |
|------|------|
| `/` | HomePage (Hero, Services, AttendanceTypes, Testimonials, Contact sections) |
| `/about` | AboutPage |
| `/blog` | BlogPage |
| `/blog/:id` | BlogDetailPage |
| `/calculator` | MacroCalculatorPage |
| `/recipes` | RecipesPage (placeholder) |

The Azion config (`azion.config.mjs`) redirects all unmatched paths to `index.html` to support SPA client-side routing.

### Blog Content

Blog posts live as individual JSON files in `src/data/Content/`. The `src/data/blogPosts.ts` file imports and re-exports them as a typed array. To add a post: create a JSON file there and add its entry to `blogPosts.ts`.

### Internationalization

All translated strings are in `src/utils/translations.ts` keyed by `en`/`pt`. Components consume them via the `useLanguage()` hook from `LanguageContext`. The `LanguageSwitcher` UI component toggles the context state.

### Styling

Tailwind CSS with a custom color palette defined in `tailwind.config.js`: `primary` (purple-based), plus `success`, `warning`, `error`, `info` semantic colors. Custom animation utilities are also defined there.
