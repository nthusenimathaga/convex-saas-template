# Convex SaaS Template

**A starting point for multi-tenant B2B SaaS on Convex: accounts, organizations, roles, invitations, plans and usage
credits, already wired together.** The parts every SaaS needs before its first real feature, built once.

Built with TanStack Start, Convex, Convex Auth, Resend, Tailwind CSS v4 and shadcn/ui, in a pnpm + Turborepo monorepo.

## What's included

**Accounts**

- Email and password sign-up and login with [Convex Auth](https://labs.convex.dev/auth), and a reset-password page
  ready for a reset provider
- Profile page with avatar upload to Convex file storage, change of email and password
- Transactional emails through [Resend](https://resend.com): welcome, new-login alert, password changed, email changed
- Per-user notification preferences (security, activity, marketing), with security emails on by default
- Terms and privacy pages, and terms acceptance at sign-up

**Organizations**

- Onboarding that creates an organization, with name and logo
- Four roles (owner, admin, editor, viewer) and one permission matrix in `apps/web/src/lib/permissions.ts`, checked in
  the UI by `usePermission` and `<Guard>`, and again on the server in the Convex mutations
- Invitations by email that expire, with accept, decline, revoke and resend, and a banner for pending invites
- Team settings: members, roles, removing a member with confirmation

**Billing**

- Plans (Free, Pro, Enterprise) defined in one file, `convex/billing/config.ts`, with seat limits and feature flags
- A usage-credit balance per organization, with top-up packs and an internal `deductTokens` mutation for metered
  features
- `checkFeatureLimit` and `hasFeatureFlag` helpers for gating features by plan, and a banner when a limit is reached
- Gateway-agnostic: the schema keeps external subscription and customer ids, so Stripe, Paddle, Paystack or PayFast
  plug in at `changePlan` and `purchaseTokens`. No payment provider is wired in yet.

**App shell**

- Authenticated layout with a collapsible sidebar, user menu and route guards
- File-based routing with TanStack Router, server rendering with TanStack Start
- The full shadcn/ui set in a shared `@workspace/ui` package

## Layout

| Path | What |
|---|---|
| `apps/web` | TanStack Start app: routes, layout, hooks, permission checks |
| `convex` | Schema, auth, organizations, invitations, billing, emails, tests |
| `packages/ui` | shadcn/ui components shared across apps |
| `.agents/skills` | Agent skills for Convex and shadcn/ui, for working on the template with an AI coding agent |

## Getting started

Needs Node 20 or later and pnpm.

```bash
pnpm install
```

Create a Convex project and start the backend. This writes the deployment URL to `.env.local`:

```bash
npx convex dev
```

Set up the signing keys for Convex Auth:

```bash
npx @convex-dev/auth
```

Set the rest of the backend's environment in the Convex dashboard or with `npx convex env set`:

| Variable | What |
|---|---|
| `SITE_URL` | Where the web app runs, e.g. `http://localhost:3000` |
| `SITE_NAME` | The product name used in emails |
| `RESEND_API_KEY` | From Resend. Without it, emails are skipped |
| `RESEND_FROM_EMAIL` | The sender address, on a domain verified in Resend |

Give the web app the deployment URL in `apps/web/.env.local`:

```bash
VITE_CONVEX_URL=https://<your-deployment>.convex.cloud
```

Then, in a second terminal:

```bash
pnpm dev
```

The app runs at http://localhost:3000.

## Making it yours

- **Plans and limits:** edit `PLANS` and `TOKEN_PACKAGES` in `convex/billing/config.ts`.
- **Roles and permissions:** edit `ROLE_PERMISSIONS` in `apps/web/src/lib/permissions.ts`.
- **UI components:** add more from shadcn/ui into the shared package:

```bash
pnpm dlx shadcn@latest add button -c apps/web
```

And import them from the `ui` package:

```tsx
import { Button } from "@workspace/ui/components/button";
```

## Tests

The billing and organization logic is tested with [convex-test](https://docs.convex.dev/testing/convex-test) and
Vitest, against an in-memory Convex backend: the Free plan seeded for a new organization, credit top-ups, deductions with
insufficient balances, and invitations blocked at the seat limit.

```bash
pnpm exec vitest run
```

## License

[MIT](LICENSE)
