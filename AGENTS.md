# Wisdom Quotes — Developer Guidelines

**Wisdom Quotes** (智慧語錄) is a static-first personal quote management web app deployable to GitHub Pages with multi-locale UI (zh-Hant default, en, ja) and local IndexedDB storage.

This project uses Bun (`bun run`).

## Commands

- Run unit verification: `bun run test:unit`
- Run E2E test suite: `bun run test:e2e`
- Build static site: `bun run build`

## Pointers

- Domain types & schema: `src/types/quote.ts`
- Storage layer: `src/lib/storage/quotes.ts`
- Import / export schema: `src/lib/import-export/schema.ts`
- i18n catalogs: `src/i18n/index.ts`
- Verification tests: `scripts/verify-demo-quotes.mjs`
- When filing or triaging an issue, read `docs/agents/issue-tracker.md`
- When opening a pull request, read `docs/agents/pull-request.md`
- Before running or reporting verification, read `docs/agents/verification.md`
- Triage labels: `docs/agents/triage-labels.md`
- Domain docs: `docs/agents/domain.md`
