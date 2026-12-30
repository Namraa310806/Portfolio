# Namraa Patel · Portfolio

**A fast, fully static developer portfolio that proves its claims.** Built with Next.js 16 and React 19, deployed to GitHub Pages, and wired to GitHub so the merged-PR list updates itself every day.

**Live site:** <https://namraa310806.github.io/Portfolio>

**Contents:** [Overview](#overview) · [Features](#features) · [Pages and sections](#pages-and-sections) · [Architecture](#architecture) · [Quick start](#quick-start) · [User manual](#user-manual) · [Customize](#customize-it-for-yourself) · [Deployment](#deployment) · [Scripts](#scripts) · [Troubleshooting](#troubleshooting) · [Notes](#known-limitations--notes)

---

## Overview

### What this is

This is the public home for my engineering work: merged upstream contributions, systems projects, experience, achievements and a downloadable resume. It is **not a starter template with placeholder text**. Every page is driven by real data, and the open-source section is generated from the GitHub API.

### What it shows

| Area | What a visitor sees |
|---|---|
| **Open source** | Merged pull requests into projects like Celery, Django, Microsoft Agent Framework and Open Food Facts, with the problem, the fix and the shipped release where confirmed |
| **Systems work** | A deep-dive on a C++ limit-order-book matching engine, with architecture diagrams |
| **Projects** | Ten projects with individual detail pages (problem, stack, architecture) |
| **Experience & education** | Roles, degrees, achievements and competitive-programming ratings |
| **Resume** | An in-site resume page plus a direct PDF download |

### Why it is built this way

- **Evidence over adjectives.** Contribution cards link to the exact PR. Claims are taken from the PR itself or the resume, and release tags are shown only when confirmed.
- **One source of truth.** Profile, links, ratings, projects and flagship contributions live in a single file (`src/data/site.ts`), so every section stays consistent.
- **Zero runtime backend.** The site is a static export: no server, no database, nothing to keep running or secure.
- **Self-updating.** A scheduled GitHub Action refreshes merged-PR data daily, so the activity dashboard is never stale.

---

## Features

**Content and data**
- Open-source dashboard with a GitHub contribution calendar and merged-PR highlights
- 17 generated detail pages for individual upstream contributions
- 10 project detail pages with architecture diagrams (React Flow)
- Single config file for profile, ratings, links, experience, education and projects
- Daily automated refresh of merged-PR data through the GitHub API

**Design and interaction**
- Dark and light themes (system-aware, toggle in the header)
- Framer Motion animations: scroll reveals, animated counters, tilt cards, magnetic buttons, typewriter text, cursor glow, scroll-progress bar and back-to-top
- Animated visuals: aurora background, gradient mesh, constellation and a racing visual
- Scrolling tech-stack marquee and an interactive engineering-ecosystem skills visualization
- Skip-to-content link and keyboard-accessible controls

**Hidden extras**
- A few easter eggs are tucked into the site (a classic keyboard cheat code and a hidden terminal palette among them). Try the Konami code, and once the terminal opens, type `help`. There is at least one more command that is not listed.

**Engineering**
- Static export (`output: "export"`) with `trailingSlash` for GitHub Pages compatibility
- Automatic base-path handling derived from the repository name, so the same code works locally and on Pages
- Unoptimised images and self-contained fonts, so the export has no external download dependencies
- TypeScript throughout, ESLint with the Next.js config, Tailwind CSS v4

---

## Pages and sections

### Routes

| Route | Page |
|---|---|
| `/` | Home: all sections below on one scrolling page |
| `/opensource` | Full list of merged contributions |
| `/opensource/[slug]` | One page per flagship contribution (17 generated) |
| `/projects` | All projects |
| `/projects/[slug]` | One page per project (10 generated) |
| `/resume` | Resume page with PDF download |
| `404` | Custom not-found page |

### Homepage sections (in order)

| Anchor | Section |
|---|---|
| `#hero` | Introduction and calls to action |
| `#activity` | Open-source dashboard: contribution calendar and merged-PR stats |
| `#opensource` | **Upstream** flagship contributions |
| `#systems` | Matching-engine deep dive |
| `#projects` | Featured projects |
| `#experience` | Experience |
| `#achievements` | Achievements and ratings |
| `#skills` | Engineering ecosystem visualization |
| `#education` | Education |
| `#contact` | Contact |

---

## Architecture

```text
 GitHub API ──(daily Action / manual run)──> scripts/fetch-prs.mjs
                                                    │
                                                    v
                          src/data/merged-prs.json  (raw merged PRs)
                                                    │  scripts/pr-data.mjs
                                                    v     (categorize, group, exclude)
                src/data/contributions.json + contributions-meta.json
                                                    │
 src/data/site.ts (profile, projects, flagship) ────┤
                                                    v
                    Next.js 16 App Router  ── next build ──>  out/  (static HTML/CSS/JS)
                                                    │
                                                    v
                                     GitHub Pages (deploy workflow)
```

### Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, static export), React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4, `class-variance-authority`, `tailwind-merge`, `clsx` |
| Animation | Framer Motion |
| Diagrams and charts | React Flow (architecture diagrams), `react-github-calendar` |
| Icons | `lucide-react`, `react-icons` |
| Theming | `next-themes` |
| Tooling | ESLint 9, `cross-env`, Node scripts for data |
| Hosting / CI | GitHub Pages, GitHub Actions |

### Project structure

```text
Portfolio/
├── .github/workflows/
│   ├── deploy.yml            # build + deploy to GitHub Pages on push to main/master
│   └── fetch-prs.yml         # daily merged-PR refresh (06:00 UTC) + manual trigger
├── public/
│   └── Namraa_Patel.pdf      # downloadable resume
├── scripts/
│   ├── fetch-prs.mjs         # pulls merged PRs from GitHub (API token or `gh` CLI)
│   ├── process-prs.mjs       # rebuilds contributions JSON from merged-prs.json (offline)
│   └── pr-data.mjs           # shared categorizing / grouping / exclusion logic
├── src/
│   ├── app/                  # routes: /, /opensource, /projects, /resume, not-found, layout, globals.css
│   ├── components/
│   │   ├── sections/         # homepage sections
│   │   ├── pages/            # routed detail pages (project, contribution, resume, lists)
│   │   ├── architecture/     # React Flow architecture diagrams
│   │   ├── visuals/          # aurora, gradient mesh, constellation, terminal card…
│   │   ├── animations/       # counters, tilt, typewriter, fade-in, cursor glow…
│   │   ├── layout/           # header, footer, theme toggle, scroll progress, back-to-top
│   │   ├── secrets/          # hidden extras
│   │   └── ui/               # button, badge, card, input, section header, tech chip…
│   ├── data/
│   │   ├── site.ts           # ← the file you edit most
│   │   ├── merged-prs.json   # generated: raw merged PRs
│   │   ├── contributions.json, contributions-meta.json   # generated
│   ├── lib/                  # utils (base-path helper, slugify), tech colours, summaries
│   ├── providers/            # theme provider
│   └── types/                # shared TypeScript types
├── next.config.ts            # static export + GitHub Pages base path
└── package.json
```

---

## Quick start

### Prerequisites

| Tool | Version |
|---|---|
| Node.js | 20.9+ (CI uses 22) |
| npm | 10+ (ships with Node) |
| Git | any recent version |

### Run it locally

```bash
git clone https://github.com/Namraa310806/Portfolio.git
cd Portfolio
npm ci
npm run dev
```

Open **<http://localhost:3000>**. Changes hot-reload. Locally the site is served from the root (`/`), with no base path.

### Build and preview the production export

```bash
npm run build                          # writes the static site to ./out
python3 -m http.server -d out 8080     # or: npx serve out
```

Open <http://localhost:8080>. (`next start` is not used, because this is a static export.)

### Build exactly as GitHub Pages does

```bash
GITHUB_REPOSITORY=Namraa310806/Portfolio npm run build:gh-pages
```

This prefixes every asset and link with `/Portfolio`, matching the live URL. Use it to check base-path behaviour; on Pages, the workflow sets this for you.

---

## User manual

### For visitors

| I want to… | Do this |
|---|---|
| Jump around the page | Use the header navigation: Home, Upstream, Systems, Projects, Experience, Achievements, Contact |
| Read about a contribution | Open **Upstream**, then click a card for its detail page and a link to the real PR |
| See everything I've merged | Go to `/opensource` |
| Read a project's story and architecture | Go to `/projects` and open any project |
| Get the resume | Visit `/resume`, or use the download button |
| Switch theme | Use the sun/moon toggle in the header |
| Find the hidden stuff | Try the Konami code, then type `help` in the terminal that appears |

### For the site owner

#### 1. Edit your content

Almost everything lives in **`src/data/site.ts`**:

| Export | Controls |
|---|---|
| `siteConfig` | Name, title, description, site URL, social links, contact, resume path |
| `ratings` | LeetCode, Codeforces and CGPA figures, reused across sections |
| `flagshipContributions` | Hand-written write-ups of your best PRs (problem, fix, shipped release) |
| `selectedContributions` / `detailContributions` | Highlight themes and detail pages |
| `experience`, `education` | Timeline entries |
| `projects` | Project cards and detail pages |
| `navLinks` | Header navigation anchors |

Replace `public/Namraa_Patel.pdf` with your own resume (keep the filename, or update `resumePath`).

#### 2. Refresh the open-source data

The **merged PR list is generated, not hand-edited**.

| Method | Command |
|---|---|
| Automatic | The `Fetch merged PRs` workflow runs daily at 06:00 UTC and commits updated JSON |
| Manual in GitHub | Actions tab → *Fetch merged PRs* → **Run workflow** |
| Locally (token) | `GH_TOKEN=<token> npm run fetch-prs` |
| Locally (GitHub CLI) | `gh auth login` then `npm run fetch-prs` |
| Rebuild from existing JSON, offline | `node scripts/process-prs.mjs` |

The fetch script searches for `author:<username> type:pr is:merged`, filters out excluded repositories, and writes `merged-prs.json`, `contributions.json` and `contributions-meta.json`. Commit the result.

#### 3. Choose what counts as "open source"

In `scripts/pr-data.mjs`:
- `FLAGSHIP_ORGS`: repositories featured as flagship upstream work
- `EXCLUDE_OWNERS` / `EXCLUDE_REPOSITORIES`: your own repos, hackathon and assessment repos are not shown as contributions
- `DISPLAY_NAMES`: friendly repository names
- `categorize()`: keyword rules that label PRs as Security, Concurrency, Performance, AI, Cloud or Backend

---

## Customize it for yourself

Want to use this as your own portfolio? Fork it, then:

1. **Update `src/data/site.ts`** with your name, links, ratings, projects, experience and education.
2. **Change the GitHub username** in `scripts/fetch-prs.mjs` (the search query `author:Namraa310806`) and in `scripts/pr-data.mjs` (`EXCLUDE_OWNERS`, `FLAGSHIP_ORGS`, `DISPLAY_NAMES`, exclusions).
3. **Replace the resume** at `public/Namraa_Patel.pdf` and update `resumePath` if you rename it.
4. **Update the site URL.** Set `siteConfig.url`, or provide `NEXT_PUBLIC_SITE_URL` at build time, so metadata and social previews point to your domain.
5. **Rewrite `flagshipContributions` honestly**, using only what the PR and your resume support.
6. **Review `src/app/globals.css`** and `src/lib/tech-colors.ts` to adjust the visual language.
7. **Remove personal details you don't want public.** `site.ts` includes contact fields; edit or delete them before publishing.

---

## Deployment

The site deploys to **GitHub Pages** through `.github/workflows/deploy.yml`.

1. Push the repo to GitHub.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main` (or `master`), or trigger **Deploy to GitHub Pages** manually. The workflow installs with `npm ci`, runs `npm run build:gh-pages`, uploads `out/`, and deploys.
4. Your site appears at `https://<username>.github.io/<repo-name>/`.

How the base path works (`next.config.ts`): when `GITHUB_PAGES=true`, the base path is `/<repository-name>`, taken from `GITHUB_REPOSITORY`. This lets the same code run at `/` locally and at `/Portfolio` in production. Internal assets such as the resume PDF go through the `withBasePath()` helper in `src/lib/utils.ts`; **always use it** for new asset or link paths so routing stays correct on Pages.

For the daily data refresh, the workflow needs **Settings → Actions → General → Workflow permissions → Read and write**, since it commits JSON back to the repository.

---

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server on port 3000 |
| `npm run build` | Static export to `out/` with no base path (local preview) |
| `npm run build:gh-pages` | Static export with the GitHub Pages base path |
| `npm run lint` | Run ESLint |
| `npm run fetch-prs` | Fetch merged PRs from GitHub and regenerate the data JSON |
| `node scripts/process-prs.mjs` | Regenerate contribution JSON from the saved `merged-prs.json` |

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Site loads but has no styles or images on GitHub Pages | The build lacked the base path. Make sure the deploy workflow ran `build:gh-pages` and Pages **Source** is *GitHub Actions* |
| Broken asset or link paths after adding a file | Wrap the path in `withBasePath()` instead of hard-coding `/…` |
| `eslint: not found` or `cross-env: not found` | Dependencies aren't installed. Run `npm ci` |
| `npm run fetch-prs` fails with an auth error | Set `GH_TOKEN`, or install the GitHub CLI and run `gh auth login` |
| The daily workflow can't push | Give the workflow **Read and write** permissions (Settings → Actions → General) |
| Open-source section looks outdated | Run the *Fetch merged PRs* workflow manually, or `npm run fetch-prs` locally and commit |
| `next start` does nothing useful | Expected: this is a static export. Serve `out/` with any static server |
| Hosting at `<username>.github.io` (user site repo) breaks paths | The base path always uses the repo name. For a user-site repo, force `basePath` to an empty string in `next.config.ts` |

---

## Known limitations & notes

- **Automated refreshes may not redeploy by themselves.** GitHub does not start other workflows from commits pushed with the default `GITHUB_TOKEN`. The daily data commit may therefore land without triggering the deploy workflow. If the live site lags behind the data, run **Deploy to GitHub Pages** manually, or trigger the deploy from the fetch workflow.
- The GitHub username is hard-coded in the fetch script; forks must change it (see [Customize](#customize-it-for-yourself)).
- The contribution `categorize()` function is a keyword heuristic, so check how new PRs are labelled.
- `package.json` still uses the placeholder name `project`; renaming it is cosmetic.
- ESLint currently reports two harmless unused-variable warnings (`setNodes` in the architecture diagram, `fireConfetti` import in the secrets component) and no errors.
- The site is fully static. There is no contact form backend; contact is via links.

---

## Contributing

This is a personal portfolio, but issues and suggestions are welcome. If you open a pull request, please run `npm run lint` and `npm run build` first.

## License

No license has been declared yet. Until one is added, all rights are reserved by the author. Add an MIT or Apache-2.0 `LICENSE` file if you want others to reuse the code, for example as a template.
