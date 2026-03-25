# Aris Developer Dashboard

You are building the Aris developer dashboard - a web app where users see real-time metrics proving Aris saves them money.

## Stack

- **Framework:** Next.js 14+ (App Router)
- **Database/Auth:** Supabase (Postgres + Auth + RLS)
- **Billing:** Stripe (one-time payments, not subscriptions)
- **Deploy:** Vercel
- **Charts:** Recharts or Chart.js
- **Theme:** Dark (#0a0a0a background, white text, monospace for values)

## Dashboard Layout

### Header Bar
- Aris branding: "Aris Dashboard" (Dashboard in blue #3b82f6)
- License status: small green dot + "Licensed"
- Live status: small green dot + "Online"
- Credit counter: "Credits: 847 / 1,000"

### Section 1: The Receipt (Universal Top Bar)
Always visible. The killer retention metric.

| Metric | Calculation | Color |
|---|---|---|
| Aris Bill | total_credits_consumed * $0.001 | Red (#ef4444) |
| API Costs Avoided | SUM((original_tokens - compressed_tokens) * provider_cost_per_token) from usage_logs | Green (#22c55e) |
| Infrastructure Saved | SUM(oom_prevented) * $0.50 from metrics_snapshots | Green (#22c55e) |
| **NET PROFIT** | (API Costs Avoided + Infra Saved) - Aris Bill | Green if positive, Red if negative. Large font. Bordered. |

### Section 2: Performance Metrics (Persona-Adaptive)
4-card grid. Switch view with tabs or auto-detect from user profile.

**Developer View** (default - Claude Code / Cursor / Copilot):

| Metric | Calculation | Display |
|---|---|---|
| Realized Cost Savings | SUM((original_tokens - compressed_tokens) * provider_cost_per_token) | Dollar amount (e.g., "$124.50") |
| Effective Context Multiplier | 1 / (1 - avg_compression_ratio). 75% compression = 4x | Multiplier (e.g., "4.2x") with subtitle "200k window -> 840k effective" |
| Latency Arbitrage | SUM(estimated_baseline_latency - actual_latency) converted to hours | Hours (e.g., "4.2 hrs saved this month") |
| Context Refreshes Skipped | COUNT(sessions where context_refreshed = false) | Integer (e.g., "47") |

**Orchestrator View** (LangGraph / OpenClaw):

| Metric | Calculation | Display |
|---|---|---|
| OOM Events Prevented | SUM(oom_prevented) from metrics_snapshots | Integer |
| Agent Loops Skipped | SUM(agent_loops_skipped) from metrics_snapshots | Integer |
| Crash Prevention Log | List of large datasets handled without crash | Scrollable list |
| Step Reduction | Side-by-side: standard agent steps vs Aris agent steps | Comparison visual |

**No-Code View** (Manus / Lovable):

| Metric | Calculation | Display |
|---|---|---|
| Heavy Tasks Processed | COUNT(usage_logs WHERE original_tokens > 100000) | Integer |
| Cost per Run | AVG(credits_consumed) from usage_logs | Dollar amount |
| Capability Unlocked | Description of tasks only possible with Aris | Text card |

### Section 3: Live Engine Comparison (Two Charts)

**Chart 1 - Price-Performance Ratio:**
- Bar or line chart comparing "Estimated Baseline Agent" vs "Aris Optimized"
- Y-axis: composite score = speed_multiplier * cost_multiplier
- Example data: Baseline latency 12s at $0.04/run vs Aris 3s at $0.005/run = 4x speed * 8x cheaper = 32x
- For MVP: hardcode synthetic baseline values. Replace with live telemetry later.

**Chart 2 - Total Systems Efficiency:**
- Two gauges/dials side by side
- Left: Speed (e.g., "17x Faster" - based on C++ vs Python benchmarks)
- Right: Cost (e.g., "75% Cheaper" - based on token compression)
- Center: green dot + "System State: Hyper-Optimized"
- For MVP: hardcode these values.

### Design Tokens

| Token | Value | Usage |
|---|---|---|
| bg-primary | #0a0a0a | Page background |
| bg-card | #111111 | Card backgrounds |
| border | #222222 | Card borders |
| text-primary | #ffffff | Main text |
| text-secondary | #888888 | Labels, uppercase |
| text-muted | #666666 | Subtitles, calculations |
| green | #22c55e | Positive values, savings |
| red | #ef4444 | Costs, negative values |
| blue | #3b82f6 | Multipliers, branding |
| purple | #a855f7 | Time savings |
| amber | #f59e0b | Counts |

## Supabase Schema

Run this migration:

```sql
-- Users (extends Supabase auth.users)
CREATE TABLE public.users (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  email TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now(),
  stripe_customer_id TEXT,
  current_tier TEXT DEFAULT 'free' CHECK (current_tier IN ('free', 'starter', 'pro', 'enterprise'))
);

-- Credits (purchase records)
CREATE TABLE public.credits (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.users(id),
  amount INTEGER NOT NULL,
  purchased_at TIMESTAMPTZ DEFAULT now(),
  stripe_payment_id TEXT,
  tier TEXT NOT NULL CHECK (tier IN ('starter', 'pro', 'enterprise'))
);

-- Usage Logs (every MCP request)
CREATE TABLE public.usage_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.users(id),
  timestamp TIMESTAMPTZ DEFAULT now(),
  original_tokens INTEGER NOT NULL,
  compressed_tokens INTEGER NOT NULL,
  model TEXT NOT NULL,
  provider_cost_per_token DECIMAL(12, 10) NOT NULL,
  credits_consumed INTEGER NOT NULL,
  session_id TEXT
);

-- Metrics Snapshots (pre-computed for dashboard performance)
CREATE TABLE public.metrics_snapshots (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.users(id),
  timestamp TIMESTAMPTZ DEFAULT now(),
  realized_cost_savings DECIMAL(10, 2),
  context_multiplier DECIMAL(5, 2),
  latency_saved_ms INTEGER,
  context_refreshes_skipped INTEGER,
  oom_prevented INTEGER,
  agent_loops_skipped INTEGER
);

-- RLS Policies
ALTER TABLE public.users ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.credits ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.usage_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.metrics_snapshots ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users read own data" ON public.users FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users read own credits" ON public.credits FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users read own usage" ON public.usage_logs FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users read own metrics" ON public.metrics_snapshots FOR SELECT USING (auth.uid() = user_id);
```

Credit balance is computed on read: SUM(credits.amount) - SUM(usage_logs.credits_consumed) for the user.

## API Routes (Next.js App Router)

| Route | Method | Auth | Purpose |
|---|---|---|---|
| `/api/auth/signup` | POST | None | Supabase auth signup, creates public.users row |
| `/api/auth/login` | POST | None | Supabase auth login, returns session |
| `/api/dashboard` | GET | User JWT | Aggregates usage_logs + metrics_snapshots into all dashboard metrics |
| `/api/credits` | GET | User JWT | Returns current credit balance (purchased - consumed) |
| `/api/checkout` | POST | User JWT | Creates Stripe checkout session for selected tier |
| `/api/webhooks/stripe` | POST | Stripe signature | Handles checkout.session.completed, adds credits |
| `/api/usage` | POST | Service role key | Called by Aris MCP server to log request and deduct credits |

## Stripe Integration

Three products with one-time prices (NOT subscriptions):

| Tier | Price | Credits | Tokens |
|---|---|---|---|
| Starter | $20 | 1,000 | 1 million |
| Pro | $200 | 10,000 | 10 million |
| Enterprise | Contact Us | Custom | Custom |

Flow:
1. User clicks "Buy Credits" on dashboard
2. POST /api/checkout with { tier: "starter" | "pro" }
3. Server creates Stripe Checkout Session, returns URL
4. User completes payment on Stripe
5. Stripe sends webhook to /api/webhooks/stripe
6. Server verifies signature, inserts row in credits table
7. Dashboard updates to show new balance

Credit math: 1 credit = optimizing 1,000 tokens. $1 = 1,000 credits.

The system routes simple requests to cheaper models without consuming credits (saves user money). Only requests that go through Aris optimization consume credits.

## Pages

| Path | Purpose |
|---|---|
| `/` | Landing/marketing (redirect to /dashboard if logged in) |
| `/login` | Email/password login |
| `/signup` | Email/password signup |
| `/dashboard` | Main dashboard (protected) |
| `/billing` | Credit purchase page with Stripe checkout |

## Environment Variables

```
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_STARTER_PRICE_ID=price_...
STRIPE_PRO_PRICE_ID=price_...
```
