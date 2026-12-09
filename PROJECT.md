# Artsome Creations: Project ka khulasa

> Naya AI: pehle `AGENTS.md`, phir `STATUS.md`. Ye file sirf khulasa hai, kam badalti hai. Roz ka haal `STATUS.md` mein.
> (Purani poori PROJECT.md: `docs/archive/PROJECT-full-2026-12-09.md`. Poori mat parho, grep karo.)

## Maqsad
2D animation, illustration aur character design studio ki landing page + work management system.
Roles: Client, Salesperson, Sale Lead, PM, Artist, Accountant, HR, Admin, Owner.

## Stack
Next.js, TypeScript, Tailwind, shadcn/ui (abhi install nahi), Supabase (Auth, Postgres, RLS, Storage, Realtime), Motion (app; helpers `src/lib/motion.tsx`, GSAP bhi wahin se), GSAP landing par. Hosting: Cloudflare Workers (OpenNext), `main` se auto-deploy. Domain abhi nahi. Repo: https://github.com/aza111222/Artsome-Creations

## Files
| Path | Kya hai |
|---|---|
| `ArtsomeCreations-Codex-Prompt.md` | Requirements ka final source (`docs/requirements.md` uski copy) |
| `docs/superpowers/plans/2026-11-28-framecraft.md` | 5 phase ka plan |
| `docs/pages.md`, `docs/database-schema.md`, `docs/role-permissions.md` | Pages, schema, permissions (schema mein purane naam/proposed; asal tables `supabase/migrations/` mein) |
| `docs/local-setup-and-hosting.md` | Windows setup aur free limits |
| `docs/topics/` | Kaam-wise tafseel (list `AGENTS.md` mein) |
| `docs/decisions.md` | Owner ke tay kiye hue faisle, ek ek line |
| `src/`, `public/`, `supabase/`, `scripts/` | App, database, tools |
| `docs/design/` | Design preview ka source (canvas: https://claude.ai/artifact/359cJrNWT925HLBLgyLE2v ). Logo `/_blob/` links sirf canvas par; asal files `references/` mein |
| `references/` | Logo, logo animation, sidebar/chat structure reference |
| `Dashboards and pages/` | Purane Stitch designs. Sirf reference |
| `.agents/skills/` | Project skills (`framecraft` mein project rules) |

## Chalana
`npm install`, `npm run dev` (http://localhost:3000), `npm run check`. Tafseel: `docs/topics/dev-setup.md`.

## Naye AI ke liye message
> Repo: https://github.com/aza111222/Artsome-Creations . `AGENTS.md` aur `STATUS.md` parho, phir "Agla qadam" karo.
