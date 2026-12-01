# Artery docs: instructions for AI tools and editors

This is the public documentation site for Artery (docs.artery.money), built on Mintlify.

- Pages are MDX files with YAML frontmatter. Configuration and navigation live in `docs.json`.
- `knowledge-base/` holds partner guides. `api-reference/` holds the API overview pages and `openapi.yaml`, from which the endpoint and webhook pages are generated.

## Rules

- **Publish only what's live.** Payouts stay on the "coming soon" page until they launch.
- **Never quote prices.** Pricing is set per country and per contract. Point to the dashboard and the agreement instead.
- **Never hard-code settlement timing.** Say the schedule is shown in the dashboard.
- **The API docs follow the code** in `Nuage-Payments/jano-money`. When the code changes, update `openapi.yaml` (or replace it with the code's Swagger export).
- **Nothing internal goes in this repo.** Every page file is publicly reachable, even if it isn't in the navigation. Review notes and plans stay out.
- **Keep the website help widget in step.** Article titles and slugs are mirrored in `components/helpArticles.ts` in the website code.

## Style

- Plain English, second person ("you"), short sentences, sentence-case headings.
- Explain a term the first time it's used.
