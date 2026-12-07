<p align="center"><img src=".github/banner.svg" alt="Estimating workbench. Quotes with an AI assistant that never does the maths." width="100%"/></p>

<p align="center">
  <a href="https://tarunshukla.com/work/estimating-workbench"><img src="https://img.shields.io/badge/Case_study-tarunshukla.com-0b2147?style=for-the-badge" alt="Case study"/></a>
  <img src="https://img.shields.io/badge/Claude_API-tool_calls-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude API"/>
  <img src="https://img.shields.io/badge/Supabase-Postgres_+_RLS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"/>
</p>

# Sixty Newton estimating workbench

A private quoting app for Sixty Newton Technical Services, a UAE specialist applicator. It covers all 14 work types, pulls material cost from Zoho Books, and produces a full quotation PDF.

## The challenge

Quotes were built by hand in spreadsheets. Rates drifted, nobody could see where a number came from, and an AI that "helps with pricing" is dangerous if it is allowed to invent a price.

## The design

```
 Estimator ──► Workbench UI ──► Engine (pure TypeScript, no I/O) ──► Quote PDF
                  ▲                    ▲
                  │ proposes           │ applies only what the user accepts
             AI assistant ─── tool calls ─┘
```

- **The engine does the maths. The model never does.** The assistant explains charges and flags over or under pricing. It proposes changes as tool calls; the engine applies them only when the estimator accepts.
- **Every rate has a source and a confidence:** Zoho Books, technical data sheet, supplier quote or manual, rated high, medium or low.
- **Issued quotes are immutable.** A change creates a new revision (R2, R3), never an overwrite.
- **Tax is always exclusive**, and tax-inclusive input is refused.
- **Cost data stays on the server.** Row level security in Postgres; service keys only in server actions.
- Seeded with 92 work stages and 219 product families with coverage from technical data sheets.
- Automatic quote follow-up emails.

## Stack

| Concern | Choice |
|---|---|
| App | Next.js 15 App Router, TypeScript strict |
| UI | Tailwind, shadcn/ui |
| Data and auth | Supabase: Postgres, Auth, row level security |
| AI | Anthropic Claude API with tool calls |
| Documents | @react-pdf/renderer |
| Tests | Vitest |
| Hosting | Vercel |

## Run it

```bash
npm install
cp .env.example .env.local   # Supabase and Anthropic keys
npm run dev
npx vitest                   # engine tests
```

---

Built by [Tarun Shukla](https://tarunshukla.com) · [GitHub](https://github.com/taarunn99) · [LinkedIn](https://www.linkedin.com/in/tarun-shukla-941054329/)
