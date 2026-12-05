# CRM & SEO Platform

An extensible SaaS foundation evolving into an integrated CRM and SEO platform, built with Next.js, TypeScript, and a modern monorepo architecture.

> **Project status:** This repository currently contains the adapted SaaS template foundation. The product-specific CRM and SEO domains are in the planning and design stage; they are not implemented product features yet.

## Project direction

The goal is to evolve the existing SaaS foundation into a modular platform for customer relationship management and search-engine optimization workflows.

The platform is intended to share common capabilities—such as authentication, account management, data access, API infrastructure, email delivery, and a reusable UI system—across independently developed product modules.

Planned product areas include:

- **CRM:** customer, organization, contact, activity, and relationship workflows.
- **SEO:** website and project management, keyword research, content optimization, and performance tracking.
- **Platform services:** authentication, authorization, settings, notifications, integrations, and shared workspace capabilities.

These are product directions, not claims that the features are already available.

## Origin and attribution

This project is a fork of the [Deessejs SaaS Template](https://github.com/deessejs/saas-template-multi-tenant).

The original repository remains configured as the Git upstream source so that future template changes can be reviewed and selectively integrated.

- **Upstream repository:** https://github.com/deessejs/saas-template-multi-tenant
- **Product repository:** https://github.com/morteza06/crm-seo-platform

The original license and copyright notices are retained. See [LICENSE](./LICENSE).

## Technology stack

The current foundation uses:

- **Monorepo:** pnpm workspaces and Turborepo
- **Application framework:** Next.js App Router
- **Language:** TypeScript
- **UI:** React and Tailwind CSS
- **Authentication:** Better Auth
- **Database access:** Drizzle ORM with PostgreSQL
- **API:** Hono and oRPC
- **Documentation site:** Fumadocs
- **Email:** shared email package with console and Resend transports
- **Testing:** Vitest and PGlite-based database test utilities

The repository configuration is the source of truth for exact dependency versions and runtime requirements.

## Repository structure

```text
.
├── apps/
│   ├── app/          # Main authenticated application
│   ├── web/          # Public website and marketing application
│   └── docs/         # Documentation application
├── packages/
│   ├── api/          # Hono API and oRPC router
│   ├── auth/         # Better Auth configuration
│   ├── cookies/      # Shared cookie utilities
│   ├── database/     # Drizzle schema, client, and database utilities
│   ├── email/        # Email templates and delivery transports
│   ├── env/          # Environment variable schemas
│   ├── eslint-config/
│   ├── typescript-config/
│   ├── ui/           # Shared UI components and styles
│   └── utils/        # Shared utilities
├── package.json
├── pnpm-workspace.yaml
└── turbo.json
```

## Application overview

### `apps/app`

The main authenticated Next.js application. The inspected baseline includes authentication flows, a protected application area, account settings, profile and security screens, sessions, connected-account UI, and a basic home page.

The current home page is a placeholder rather than a completed business dashboard. Some settings and account-integration screens are UI implementations whose complete server-side behavior or provider configuration still requires verification.

### `apps/web`

The public-facing website application. It is separate from the authenticated product application.

### `apps/docs`

The documentation application, based on Fumadocs.

## Shared packages

| Package | Responsibility |
| --- | --- |
| `@workspace/api` | Hono API, middleware, and oRPC integration |
| `@workspace/auth` | Better Auth server configuration |
| `@workspace/cookies` | Shared cookie utilities |
| `@workspace/database` | Drizzle database client and schema |
| `@workspace/email` | Email templates and delivery |
| `@workspace/env` | Runtime environment validation |
| `@workspace/ui` | Shared UI components, styles, and design foundations |
| `@workspace/utils` | Shared utilities |
| `@workspace/eslint-config` | Shared ESLint configuration |
| `@workspace/typescript-config` | Shared TypeScript configuration |

## Development setup

### Prerequisites

The repository currently declares:

- Node.js `24.x`
- pnpm `11.0.0`
- Docker, or an accessible PostgreSQL instance for database-backed workflows

Check the root `package.json` and `pnpm-workspace.yaml` if these requirements change.

### Install dependencies

From the repository root:

```powershell
pnpm install
```

### Configure environment variables

The monorepo uses one root environment file. Copy `.env.example` to `.env`:

```powershell
Copy-Item .env.example .env
```

At minimum, configure:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `BETTER_AUTH_SECRET` | Better Auth secret; use at least 32 characters |

The example file also documents optional settings, including `BETTER_AUTH_URL`, `ALLOWED_ORIGINS`, `TEST_DATABASE_URL`, `AUTH_SECRET`, public application metadata, and mail transport settings.

Generate a secure secret rather than reusing an example value. For example, where OpenSSL is available:

```bash
openssl rand -base64 32
```

The environment schema is maintained in `packages/env/src/schema.ts`. Client-side `NEXT_PUBLIC_*` values are embedded into browser bundles at build time and must not contain secrets.

### Database and authentication setup

The repository provides these root-level commands:

```powershell
pnpm auth:generate
pnpm db:push
```

Review the environment configuration and verify the PostgreSQL target before running database commands. In particular, do not run schema push or migrations against a database containing data you need to preserve.

### Start development

```powershell
pnpm dev
```

## Root-level commands

The following scripts are defined in the root `package.json`:

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start development tasks |
| `pnpm build` | Build workspace projects |
| `pnpm lint` | Lint workspace projects |
| `pnpm format` | Format workspace projects |
| `pnpm typecheck` | Type-check workspace projects |
| `pnpm test` | Run workspace tests |
| `pnpm db:generate` | Generate database migrations |
| `pnpm db:migrate` | Run database migrations |
| `pnpm db:push` | Push the Drizzle schema to the configured database |
| `pnpm db:studio` | Open Drizzle Studio |
| `pnpm auth:generate` | Generate the authentication schema |
| `pnpm env:check` | Check the environment package |
| `pnpm dedupe:check` | Check dependency deduplication |

Database scripts are defined by `@workspace/database`. Inspect their package-level implementations before using them.

> Do not rely on commands from older template documentation unless they exist in the current package manifests. For example, the root package currently does not define a `test:integration` script.

## Current baseline and areas for review

The repository has been inspected as a starting point for product development. The following are review findings and follow-up work, not completed product capabilities:

- The authenticated home page is currently a basic placeholder.
- The API includes example user operations that use mock data rather than a complete persistent business domain.
- API authentication middleware exists, but a product-level authorization model and resource-level access rules still need to be designed.
- Several settings flows need stronger error handling and verification against the configured Better Auth version.
- Social-account UI is present, but provider credentials and server-side provider configuration were not found in the inspected configuration.
- The application proxy provides UI route protection; API endpoints still require their own authorization checks.
- Internationalization and right-to-left layout support are not yet established as complete platform capabilities.
- CRM and SEO domain models, workflows, and modules remain to be designed and implemented.

## Architecture and engineering principles

The platform should evolve incrementally, keeping shared infrastructure separate from product domains.

Guiding principles:

1. **Modular boundaries:** keep CRM, SEO, and shared platform capabilities separated.
2. **Server-side authorization:** enforce access rules at API and data boundaries, not only in the UI.
3. **Validated data access:** use explicit schemas, typed contracts, and controlled database operations.
4. **Testable changes:** add focused tests with each independently delivered feature.
5. **Documented decisions:** record significant architecture decisions and their trade-offs.
6. **Safe database operations:** verify the target environment before running migrations or database mutations.
7. **Upstream awareness:** keep the original template remote available and review upstream changes before integrating them.

## Git remotes and upstream updates

The local Git configuration is intended to use two remotes:

- `origin` — the personal CRM & SEO Platform fork.
- `upstream` — the original Deessejs SaaS Template repository.

Fetch upstream changes for review:

```bash
git fetch upstream
```

Review differences before integrating them into the product branch. Do not merge or rebase upstream changes blindly; resolve conflicts deliberately and run the relevant checks afterward.

## CI/CD

The template includes GitHub Actions workflows for code quality and delivery checks, including linting, type checking, building, and tests. Review the workflow files in `.github/workflows/` for the exact triggers and job configuration.

## License

This repository is derived from the Deessejs SaaS Template and retains its original [MIT License](./LICENSE). Preserve the original copyright and license notices in accordance with the license terms.

## Project documentation

Detailed engineering notes and architecture decisions should live in the `docs/` directory rather than turning this README into an exhaustive implementation manual.

Suggested documentation areas:

- `docs/architecture/current-state.md` — inspected repository baseline
- `docs/architecture/architecture-decisions.md` — accepted technical decisions
- `docs/architecture/crm-domain.md` — CRM domain design
- `docs/architecture/seo-domain.md` — SEO domain design
- `docs/development-workflow.md` — development, testing, and Git workflow
