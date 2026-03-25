# Aris Developer Dashboard

Developer dashboard for the Aris AI optimization platform. Shows real-time metrics: cost savings, context expansion, latency improvements, and net profit.

## Stack

- Next.js 14+ (App Router)
- Supabase (Postgres + Auth + RLS)
- Stripe (pay-as-you-go credits)
- Vercel (deployment)

## Quick Start

1. Clone this repo
2. Copy `.mcp.json.example` to `.mcp.json` and add your Supabase access token
3. Open Claude Code: `claude`
4. Follow the build sequence in `CLAUDE.md`

## Build with Claude Code

This repo is designed to be built using Claude Code. The `CLAUDE.md` file contains the complete spec - Claude Code reads it automatically.

See the full guide: [Aris Dashboard - Build Guide](https://www.notion.so/32e5261aa159811e841adf544a1bbe48)
