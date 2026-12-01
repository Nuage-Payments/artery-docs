# Artery docs (docs.artery.money)

Mintlify project holding the public **knowledge base** and **API docs**.

- Preview locally: `npx mint dev` from this folder, then open http://localhost:3000
- Navigation and branding: `docs.json`
- Knowledge base articles: `knowledge-base/*.mdx`
- API pages: `api-reference/*.mdx`

## Rules for writing here

- **Publish only what's live.** Payouts stay on the "coming soon" page until the service launches.
- **No prices.** Pricing is set per country and can include more than one price, so articles point to the dashboard and agreement instead of quoting numbers.
- **No hard-coded settlement timing.** Schedules will shorten over time; articles say the schedule is shown in the dashboard.
- **Keep the website's help widget in step.** Article titles and slugs are mirrored in `components/helpArticles.ts` in the website code.

## Before going live

1. **Videos:** upload the partner videos to the Artery YouTube channel, then replace each `{/* VIDEO: ... */}` placeholder with a privacy-enhanced embed (`youtube-nocookie.com`).
2. **API reference:** engineering supplies the OpenAPI file. Mintlify then generates the endpoint pages from it, and the hand-written endpoint pages here are replaced.
3. **Hosting:** connect this folder (in a git repo) to a Mintlify account and point `docs.artery.money` at it.
