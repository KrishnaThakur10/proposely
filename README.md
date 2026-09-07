# Klivion

**Proposals & invoices that get you paid faster.**

Klivion is a SaaS platform for freelancers and agencies to create proposals, send invoices, accept online payments, and manage clients — all in one place. Built for the Indian freelance market.

🔗 **Live app:** [klivion.vercel.app](https://klivion.vercel.app)

---

## Features

- **Proposals** — Rich-text proposal editor (Tiptap), public shareable link, client e-signature, PDF export
- **Invoices** — Line items, tax calculation, auto-numbering, public payment page
- **Online Payments** — Each freelancer connects their own Razorpay account; money flows directly from client to freelancer
- **Client Management** — Simple CRM for tracking clients across proposals and invoices
- **AI Proposal Generation** — Generate proposal drafts with Google Gemini (Pro plan)
- **Subscription Plans** — Free and Pro tiers with monthly usage limits
- **Dashboard** — Real-time stats on earnings, proposals, invoices, and clients
- **Auth** — GitHub OAuth login via NextAuth v5
- **Onboarding** — 3-step guided setup for new users

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16.2.6 (App Router, Server Actions) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| UI Components | shadcn/ui + radix-ui |
| ORM | Prisma 7.8.0 (`@prisma/adapter-pg`) |
| Database | Supabase PostgreSQL (Session Pooler) |
| Auth | NextAuth v5 (beta), JWT strategy, GitHub OAuth |
| Rich Text Editor | Tiptap |
| Payments | Razorpay (per-freelancer connected accounts) |
| AI | Google Gemini API (`gemini-2.0-flash`) |
| PDF Export | jsPDF + html2canvas (client-side) |
| Deployment | Vercel (Hobby plan) |

---

## Getting Started

### Prerequisites

- Node.js 18+
- A Supabase PostgreSQL database
- A GitHub OAuth App (for login)
- A Razorpay account (for payment testing)
- A Google Gemini API key (for AI proposal generation)

### 1. Clone and install

```bash
git clone https://github.com/<your-org>/klivion.git
cd klivion
npm install
```

> `postinstall` runs `prisma generate` automatically.

### 2. Configure environment variables

Create a `.env` file in the project root:

```bash
DATABASE_URL="postgresql://postgres.xxx:password@aws-xxx.pooler.supabase.com:5432/postgres"
AUTH_SECRET="..."
NEXTAUTH_URL="http://localhost:3000"
GITHUB_CLIENT_ID="..."
GITHUB_CLIENT_SECRET="..."
RAZORPAY_KEY_ID="rzp_test_..."
RAZORPAY_KEY_SECRET="..."
NEXT_PUBLIC_RAZORPAY_KEY_ID="rzp_test_..."
RAZORPAY_WEBHOOK_SECRET="..."
GEMINI_API_KEY="AIza..."
ADMIN_SECRET="your_admin_secret"
```

> Use the Supabase **Session Pooler** connection string (port `5432`), not the direct connection.

### 3. Set up the database

```bash
npx prisma migrate dev
```

### 4. Run the dev server

```bash
npm run dev
```

App runs at `http://localhost:3000`.

---

## Project Structure

```
klivion/
├── app/
│   ├── (dashboard)/dashboard/       # Authenticated app (proposals, invoices, clients, settings)
│   ├── proposals/[token]/page.tsx   # Public proposal view
│   ├── invoices/[id]/page.tsx       # Public invoice view + payment
│   ├── api/
│   │   ├── auth/[...nextauth]/      # NextAuth route
│   │   ├── ai/proposal/             # Gemini AI generation
│   │   ├── razorpay/                # Order, verify, webhook
│   │   └── admin/upgrade/           # Manual plan upgrades
│   ├── page.tsx                     # Landing page
│   └── privacy|terms|refund-policy|shipping-policy|contact/  # Legal pages
├── components/                      # UI components (sidebar, editor, modals, etc.)
├── lib/
│   ├── auth.ts                      # NextAuth config
│   ├── db.ts                        # Prisma singleton (pooled for serverless)
│   ├── plans.ts                     # Subscription plan limits (source of truth)
│   └── utils.ts
├── prisma/schema.prisma             # Database schema
└── public/
```

---

## Subscription Plans

| Feature | Free | Pro (₹499/mo) |
|---|---|---|
| Proposals | 3/month | Unlimited |
| Invoices | 5/month | Unlimited |
| Clients | 5 total | Unlimited |
| Online payments | ❌ | ✅ |
| AI proposals | ❌ | ✅ |

Plan limits are defined in `lib/plans.ts`. Billing is currently manual: a user pays via a Razorpay payment link, emails a screenshot, and an admin runs:

```bash
curl -X POST https://klivion.vercel.app/api/admin/upgrade \
  -H "Authorization: Bearer $ADMIN_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "plan": "pro"}'
```

Automated billing via Razorpay Subscriptions is planned once GST/business registration is complete.

---

## Payment Architecture

Klivion is **not** a payment aggregator. Each freelancer connects their own Razorpay account, and payments flow directly from client to freelancer.

1. Freelancer adds their Razorpay Key ID + Secret in Settings.
2. Client opens a public invoice and clicks **Pay Now**.
3. `api/razorpay/order` creates a Razorpay order using the freelancer's keys.
4. The Razorpay checkout modal opens client-side.
5. `api/razorpay/verify` validates the HMAC-SHA256 signature against the freelancer's secret and marks the invoice paid.
6. `api/razorpay/webhook` handles asynchronous `payment.captured` events as a backup confirmation path.

> Currently running in Razorpay **test mode**, pending live account activation.

---

## Known Gotchas

- **Next.js 16:** `params` is async — always `await props.params`. Middleware exports `proxy`, not `default`. Don't pass `--turbopack` in the build script (breaks Vercel).
- **Prisma + Supabase:** Use the Session Pooler URL. Pool `max` must be `1` (Supabase session mode caps at 15 total connections). The Prisma singleton must be saved to `globalThis` in **both** dev and production.
- **Tailwind v4:** The Google Fonts `@import` must be line 1 of `globals.css`. There is no `tailwind.config.ts`.
- **NextAuth v5:** Use `AUTH_SECRET`, not `NEXTAUTH_SECRET`. Logout is done via `fetch("/api/auth/signout", { method: "POST" })` from the client — do not import `signOut` in client components.
- **`UserSettings` is the onboarding flag** — its absence signals a new user. Never auto-create it on signup.
- **TypeScript strict mode on Vercel** — implicit `any` fails the build; always type explicitly.

See `CLAUDE.md` for the full list of project context, conventions, and pending work.

---

## Roadmap

- [ ] Go live on Razorpay (submit activation, swap test keys for live keys)
- [ ] Analytics with PostHog
- [ ] Proposal/invoice templates library
- [ ] Email notifications (pending custom domain)
- [ ] Automated subscription billing
- [ ] Google OAuth login

---

## License

Proprietary — all rights reserved.

## Contact

**klivion@gmail.com**
