# Vibe Looks

**What does a vibe-coded website actually look like?**

Vibe Looks finds public GitHub repos with commits signed by an AI coding agent (Claude Code, GitHub Copilot, Cursor, Devin and Jules) and keeps the ones that have a web front end. It then reads each one for its stack, libraries, colours, fonts and styling effects. The results become an interactive report that you can filter by agent.

**Live at [vibelooks.aidanb.io](https://vibelooks.aidanb.io)**

## At a glance

The current report (generated 9 Dec 2026) covers:

| | |
|---|---|
| Commit window | May 2025 – Dec 2026 (85 weeks) |
| Repos with a web front end | 37,446 |
| Front ends scanned for styles | 37,098 |
| Agents tracked | 5 |

| Agent | Repos discovered |
|---|---:|
| Claude Code | 29,292 |
| GitHub Copilot | 27,275 |
| Jules | 27,176 |
| Cursor | 23,827 |
| Devin | 18,574 |

A repo worked on by more than one agent is counted once for each agent.

## What's in the report

- **Trends over time.** Weekly rise and fall of the most common choices, such as Tailwind 4, Next.js, Inter, gradient text, glow shadows and the ✨ Sparkles icon.
- **The typical site.** A composite "specimen" of the most common choices for the selected agent.
- **The stack.** Frameworks, meta-frameworks, styling and UI libraries, and the most common dependencies.
- **The look.** Accent colours, fonts, corner radius, gradients, effects (backdrop blur, glow, emoji in the UI), Lucide icons and emoji.
- **Agent fingerprints.** How each agent's output differs from the others, as a heatmap.
- **Who else was here?** Agent config files found in the repo root, such as `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `GEMINI.md` and `.windsurfrules`.

Every section responds to the agent filter, so you can compare all agents with any single one.

## How it works

```
GitHub commit search ──▶ data/vibelooks.db ──▶ web/public/summary.json ──▶ static React site
      (npm run crawl)          SQLite          (npm run report)                (web/)
```

1. **Discover.** Commit search finds repos by agent signature: the `Co-Authored-By: Claude <noreply@anthropic.com>` trailer, the `cursoragent@cursor.com` email, or a bot author such as `copilot-swe-agent[bot]`, `devin-ai-integration[bot]` or `google-labs-jules[bot]`.
2. **Packages.** Fetches each repo's `package.json` to detect front-end frameworks and libraries.
3. **Styles.** Scans the front-end repos for colours, fonts, radii and CSS effects.
4. **Report.** Summarises each metric overall, per agent and per week into `summary.json`.
5. **Site.** A Vite + React + Tailwind app renders that JSON. There is no backend.

For how the fingerprints were chosen and where they fall short, see [RESEARCH.md](RESEARCH.md).

## Project layout

```
scripts/
  crawl.ts        resumable three-stage crawler (discover → packages → styles)
  report.ts       aggregates the database into summary.json
  lib/            GitHub client, SQLite, package and style analysis, colour maths
web/
  src/            React app: App.tsx plus BarChart, Heatmap, Specimen and Trends components
  public/         summary.json (the site's only data), CNAME, favicon
data/             crawl output (git-ignored)
RESEARCH.md       methodology notes
```

## Running it

Requires Node ≥ 22.18 (`.node-version` pins 24). The crawler uses Node's built-in TypeScript and SQLite support, so it has no dependencies to install.

### The site

```sh
cd web
npm ci
npm run dev      # http://localhost:5173
npm run build    # outputs web/dist
npm run lint     # oxlint
```

The site reads the committed `web/public/summary.json`, so you don't need to run the crawler to work on the front end.

### The crawler

```sh
cp .env.example .env     # add a GitHub token (read-only access to public repos is enough)
npm run crawl -- --from 2026-09-22 --to 2026-09-28 --per-agent 100
npm run report           # writes data/summary.json and web/public/summary.json
```

| Flag | Default | Meaning |
|---|---|---|
| `--from` | 6 days before `--to` | First commit day to search |
| `--to` | yesterday | Last commit day to search |
| `--per-agent` | `100` | New repos to find per agent per day |
| `--stage` | all | Run only `discover`, `packages` or `styles` |
| `--concurrency` | `4` | Parallel requests |

The crawl can be resumed. Each stage does only the work still missing, so you can interrupt it and run it again safely. Without `--stage`, it works one week at a time, newest first, so recent data is usable before the backfill finishes.

## Deployment

The site is static. `.github/workflows/pages.yml` deploys it to GitHub Pages on every push to `main` that touches `web/`. To refresh the data, run `npm run report` locally and commit the updated `web/public/summary.json`.

It is served from its own subdomain, `vibelooks.aidanb.io`, so the base path is `/`. This setup needs:

- a `CNAME` DNS record for `vibelooks` that points to `aidanbell.github.io`
- Settings → Pages → Source set to "GitHub Actions"

To serve the site under a path instead (e.g. `/vibelooks/`), build with `VITE_BASE=/vibelooks/` and remove `web/public/CNAME`.

## Caveats

- **The sample is self-selected.** Fingerprints find only repos that leave a visible trace, so the sample leans toward people who keep the default commit trailers. Treat the numbers as trends, not a census.
- **Snapshots, not current state.** Files are read at the commit where the repo was discovered, so the report shows what each repo looked like at that point.
- **Codex isn't covered.** Its bot doesn't author commits, so it has no commit signature to search for.

## Roadmap

- **Automated refreshes.** Run the crawl and report on a weekly GitHub Actions cron, so the site stays current without manual work.
- **More agents.** Use file-based signals (`AGENTS.md`, `.cursor/rules`) to discover repos from agents that don't sign their commits, such as Codex.
- **A human-written baseline.** Crawl a comparable sample of repos with no AI fingerprint, to show what is distinctive about AI-built sites rather than what all sites share.
- **Screenshots and visual clustering.** Capture live deployments, have a small model label each site's "vibe", and cluster sites that look alike.
- **Beyond React.** Broaden detection to Python, Rails and other stacks, and to component libraries such as shadcn/ui.
- **Per-model trends.** The Claude trailer now names the model, so trends could be split by model version.
- **Interactivity.** Shareable filter URLs, a per-repo drill-down, and downloadable data.
- **Better sampling.** Weight by stars or deployment, and handle forks and templates, to reduce skew from throwaway repos.
