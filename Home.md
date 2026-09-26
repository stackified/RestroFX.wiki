# Restro FX Wiki

This repository holds the marketing website for **Restro FX**, a forex and CFD broker. It presents
the broker's account types, trading platforms, markets, partner programs and legal documents, and
sends visitors to the Restro FX client portal to register, log in and fund accounts.

Built for Restro FX by [Stackified](https://github.com/stackified). The code is proprietary and
owned by Restro FX; the repository is public for portfolio purposes.

GitHub Pages site (built from `dev`): https://stackified.github.io/RestroFX/

## At a glance

| | |
|---|---|
| Framework | Next.js 14 (App Router), static export |
| Language | TypeScript |
| Styling | Tailwind CSS with shadcn-style components |
| Animation | Framer Motion, Motion, and React Three Fiber for a few canvas effects |
| Repository layout | npm workspaces monorepo (`apps/web` plus shared `packages/*`) |
| Backend | None in this repository; accounts live on the separate client portal |
| Hosting | GitHub Pages from `dev`, and a `deploy-prod` branch for Hostinger from `main` |

## Pages in this wiki

- [[Getting Started|Getting-Started]]: install, run, lint and build locally
- [[Architecture|Architecture]]: monorepo layout, shared packages, base path handling
- [[Pages and Features|Pages-and-Features]]: every route and the site-wide components
- [[Deployment|Deployment]]: the "Multi-Tier Deployment" workflow and the branch flow

## Contributing and security

See [CONTRIBUTING](https://github.com/stackified/RestroFX/blob/main/.github/CONTRIBUTING.md)
and, for vulnerabilities, [SECURITY](https://github.com/stackified/RestroFX/blob/main/.github/SECURITY.md).
