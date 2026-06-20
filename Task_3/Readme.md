# Task 3 — SEO Blog Pack AI

An AI tool that turns a single business brief into a complete, ready-to-publish SEO content package — keyword research, content clusters, a full long-form blog post, FAQs, metadata, social captions, local SEO variants, and competitor insights — generated in one pass using Google's Gemini API.

**Live Demo:** [ai-blog-pack.vercel.app](https://ai-blog-pack.vercel.app/)

## What It Does

You fill in a short brief about your business (name, description, industry, audience, location, target keyword, tone, and desired article length), and the app generates a full "SEO pack" for that brief:

1. **Keyword Intent Mapping** — classifies your primary keyword's search intent, difficulty, and volume, plus secondary keyword notes
2. **Content Clusters** — a pillar topic with subtopics and internal linking suggestions
3. **Blog Outline** — H1/H2/H3 structure for the article
4. **Full Blog Post** — a complete article (1000–3000 words, your choice) written in markdown, in the tone you select
5. **FAQs** — 8 SEO-optimized question/answer pairs for the primary keyword
6. **Metadata** — meta title, meta description, URL slug, and call-to-action suggestions
7. **Social Posts** — ready-to-post captions for Twitter, LinkedIn, Instagram, and Facebook
8. **Local SEO Variants** — location-specific keyword and listing suggestions, plus Google Business Profile tips
9. **Competitor Insights** — strengths, gaps, and opportunities based on the competitor URLs you provide

Generated packs are saved automatically and can be revisited from your dashboard or history, exported as JSON, or deleted.

## Tech Stack

- **Framework:** TanStack Start (React 19 + TanStack Router, SSR-capable)
- **Build tool:** Vite
- **Styling:** Tailwind CSS v4 + shadcn/ui (Radix UI primitives)
- **AI:** Google Gemini API (`gemini-2.5-flash` via `@google/generative-ai`)
- **State/Data:** TanStack Query
- **Forms:** React Hook Form + Zod
- **Storage:** Browser `localStorage` (no backend database — all projects and the API key are stored client-side)
- **Package manager:** Bun
- **Deployment:** Vercel

## Project Structure

```
Task_3/
├── src/
│   ├── components/
│   │   ├── AppShell.tsx       # Shared app layout/navigation
│   │   └── ui/                # shadcn/ui components (button, dialog, select, etc.)
│   ├── routes/
│   │   ├── index.tsx          # Landing page
│   │   ├── dashboard.tsx      # Overview of saved SEO packs
│   │   ├── generate.tsx       # Brief form + generation flow
│   │   ├── results.$id.tsx    # View a generated SEO pack
│   │   ├── history.tsx        # Past generations
│   │   ├── saved.tsx          # Saved/bookmarked packs
│   │   └── settings.tsx       # Gemini API key + data export/clear
│   ├── services/
│   │   └── gemini.ts          # All Gemini prompt logic and SEO pack generation
│   ├── lib/
│   │   ├── storage.ts         # localStorage persistence for projects
│   │   ├── error-capture.ts
│   │   └── utils.ts
│   ├── router.tsx
│   ├── server.ts
│   └── styles.css
├── package.json
└── vite.config.ts
```

## Getting Started

### Prerequisites

- [Bun](https://bun.sh/) installed
- A free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

### Installation

```bash
git clone https://github.com/Tejasva26/FUTURE_PE_01.git
cd FUTURE_PE_01/Task_3
bun install
```

### Run Locally

```bash
bun dev
```

Open the app in your browser at the local URL shown in the terminal.

### Adding Your Gemini API Key

The API key is **not** required at build time — it's entered directly in the app:

1. Open the app and go to **Settings**
2. Paste your Gemini API key (get one free at [Google AI Studio](https://aistudio.google.com/app/apikey))
3. Click **Save** — the key is stored in your browser's `localStorage`

Alternatively, for local development you can pre-fill it via an environment variable: copy `.env.example` to `.env` and set `VITE_GEMINI_API_KEY`.

### Useful Scripts

| Command | Description |
|---|---|
| `bun dev` | Start the dev server |
| `bun run build` | Production build |
| `bun run preview` | Preview the production build |
| `bun run lint` | Run ESLint |
| `bun run format` | Format code with Prettier |

## How Generation Works

When you submit the brief on the **Generate** page, the app calls Gemini in sequence to build each part of the pack — keyword intent → content clusters → outline → full blog → FAQs → metadata → social posts → (in parallel) local SEO and competitor insights — showing live progress for each step. The finished pack is saved to your browser storage and you're taken to its results page.

## Notes

- All data (your generated packs and API key) lives in your browser only — clearing browser storage or switching devices will not carry your history over. Use **Settings → Export Data** to back up your projects as JSON.
- This is a frontend-only demo: there is no server-side database.

## About This Task

This project is part of the **Future Interns** internship task series, submitted as `Task_3` of the [FUTURE_PE_01](https://github.com/Tejasva26/FUTURE_PE_01) repository.

