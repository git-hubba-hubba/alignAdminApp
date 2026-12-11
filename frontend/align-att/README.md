# AT&T Align

An interactive React + Vite executive proposal with career pathways, shared-value exploration, incentive and pilot-budget calculators, and presentation mode.

## Local development

Use Node.js 24 and the package manager pinned in `package.json`.

```sh
corepack pnpm install --frozen-lockfile
corepack pnpm dev
```

## Render deployment

The React source must be tracked as ordinary files in the main repository. Do not commit `frontend/align-att` as an embedded repository or Git submodule: a Git pointer alone does not supply `package.json` to Render. From the workspace root, `git ls-files frontend/align-att/package.json` must print that file's path.

Deploy this client-only app as a **Static Site**. A running Node web server or start command is not required. The app has no backend, secrets, or required runtime environment variables.

### Dashboard settings

| Setting | Value |
| --- | --- |
| Service type | Static Site |
| Root Directory | `frontend/align-att` if the repository contains the entire workspace; leave empty if this app directory is the repository root |
| Build Command | `corepack pnpm install --frozen-lockfile --prod=false && corepack pnpm run build` |
| Publish Directory | `dist` |
| Node version | `NODE_VERSION=24` |

Connect the source repository in Render, apply these settings, and deploy. Include `pnpm-lock.yaml` in the repository. Do not upload `node_modules` or treat `index.html` alone as the complete app: Vite must compile the React source.

### Blueprint

A `render.yaml` is included at both supported repository roots:

- The workspace-root Blueprint sets `rootDir: frontend/align-att`.
- The app-root Blueprint builds directly from this directory.

Choose **New → Blueprint** in Render and connect the appropriate repository. Each Blueprint defines the same static service. Use one deployment setup.

The Blueprint includes a fallback rewrite from `/*` to `/index.html` for future client-side routes. For manual Dashboard setup, add this rule under Redirects/Rewrites if adding URL-based routing. Current proposal tabs use React state and do not require individual URLs.

Render static sites are publicly accessible by default. The interface contains a proposal rather than approved AT&T policies; keep confidential internal information out of a public deployment.

## Verify production output

```sh
corepack pnpm run build
corepack pnpm preview
```

The output is `dist/`. Public AT&T references are listed inside the proposal; program rates, budgets, selection criteria, and outcomes are explicitly proposed assumptions.

Deployment documentation: https://render.com/docs/static-sites
Blueprint specification: https://render.com/docs/blueprint-spec
