# bnsh.tech

The public operating layer of **BNSH** — a technology, design, automation and experimental systems studio.

## What lives here

- **Projects** — products and systems built under BNSH.
- **Lab** — experiments, prototypes and works in progress.
- **Journal** — notes, ideas and technical explorations.
- **GitHub-connected activity** — the wider open-source ecosystem remains the source of truth.

## Stack

- Next.js
- TypeScript
- Tailwind CSS
- Static-first architecture with server-side GitHub integration where useful

## Development

Use Node.js 22 (as in CI). The committed lockfile pins the build dependencies.

```bash
npm ci --ignore-scripts
npm run dev
```

Open `http://localhost:3000`.

## Updating the site

### Manual update

Use a clean working tree and fast-forward-only Git updates so local work is never silently overwritten:

```bash
git status --short
git fetch --tags --prune
git pull --ff-only origin main
npm ci --ignore-scripts
npm run lint
npm run build
```

If the update introduces a problem, restore the last known-good commit and rebuild:

```bash
git log -n 5 --oneline
git checkout <known-good-commit> # a revision with a committed lockfile
npm ci --ignore-scripts
npm run build
```

Do not force-push `main` as part of routine site maintenance.

### Automatic deployment

Deployment automation is intentionally separate from this repository's validation workflow. The repository currently validates changes with GitHub Actions but does not define a production deployment target here. Configure or change automatic deployment only after the actual hosting provider and deployment source are confirmed.

## Principles

1. Build useful things.
2. Keep systems understandable.
3. Prefer clean interfaces and durable architecture.
4. Treat experiments as first-class work.
5. Keep the website lightweight and fast.

## Repository structure

```text
app/            Application routes and pages
components/     Reusable interface components
lib/            Data and integrations
public/         Static assets
```

## Status

The first version is under active construction.
