# AGENTS.md: Artsome Creations (har AI ke liye, Claude, Codex, Gemini, sab)

**Sakht hadd:** sirf `STATUS.md` ke "Agla qadam" par kaam karo. Koi aur page, feature ya "behtari" owner ke kehne ke baghair shuru nahi. Kuch samajh na aaye to poochho, andaza mat lagao.

## Shuru karte waqt (hamesha, is tarteeb se)
1. `STATUS.md` parho. Us mein "Abhi ka kaam" block hai: kahan tak pohanche, agla qadam.
2. `git status`, `git diff --stat`, `git log -5`. Yahan se pata chalta hai ke beech mein kya adhoora reh gaya (STATUS purani ho sakti hai, git jhoot nahi bolta).
3. Baqi docs sirf tab jab kaam unse juda ho (neeche "Kahan kya hai"). Poori repo ya bari files na parho. Pehle grep.
4. Owner ne kaam ka naam bataya to wahi karo. Na bataya to STATUS ka "Agla qadam".

## Owner se baat
- Asaan Roman Urdu, chhote jawab. Owner AI/tech ke bhari lafz nahi samajhta: seedhi zubaan.
- Technical faisle (tools, structure, tareeqa) khud lo, phir ek line mein batao kya kiya. Sirf business ke faisle poochho (3-4 sawal, options ke saath).
- Seedha aur sachcha: galti ho to batao, kharab idea ho to batao.
- Code, commit messages, file names English mein. UI mein naam hamesha "Artsome Creations" ("FrameCraft" purana naam hai).
- Pehle discuss, phir execute. Bari ya na-wapas-hone wali cheez (online DB, deploy, delete) se pehle owner se poochho.

## Kaam ke usool
- Ek waqt mein ek task. Har chhote qadam ke baad commit (WIP ho to `wip:` se shuru). Phase ke end par test aur owner ki manzoori.
- `.env` aur secrets kabhi commit ya chat mein nahi.
- Nayi table: grant + RLS (`is_enabled()` aur active role) + pgTAP test lazmi. Browser sirf parhta hai, likhna functions se.
- Migration do jagah: `supabase/migrations/` (file) aur online. Tarteeb: **pehle online migration, phir main mein merge** (main khud Cloudflare par deploy hota hai).
- Har naya UI text dono translation files (English, Roman Urdu) mein.
- UI badle to screenshot se khud check karo (Playwright). Logic/DB ke kaam mein browser nahi, test ya script.
- Check: `npm run check`. Local DB: `npm run db:test`.
- Jahan zarurat ho relevant skill parho aur lagao, aur owner ko batao kaunsi lagi.

## Skills: takrao par upar wali jeetay
1. `ArtsomeCreations-Codex-Prompt.md` (root wali parho; `docs/requirements.md` uski copy hai, dono mat parho): brand colors, fonts, layout.
2. `frontend-design`: app aur dashboards. 3. `design-taste-frontend`: sirf landing page. 4. `ui-ux-pro-max`: UX/accessibility reference.
5. `impeccable`: bane hue screens ka review. `scripts/impeccable` launcher binary download karta hai: owner ki ijazat ke baghair na chalao, skill ka fallback lo.
6. `shadcn`: components (abhi install nahi). 7. `vercel-*`: React/Next code aur review.
8. Motion: app mein `animate`, `emil-design-eng`, helpers `src/lib/motion.tsx`; `gsap-*` sirf landing.
9. Database: `supabase`, `supabase-postgres-best-practices`. Project ke apne rules: `framecraft`.

## Kahan kya hai (zaroorat par parho)
| Kaam | File |
|---|---|
| Project ka khulasa, stack, files | `PROJECT.md` |
| Abhi kya chal raha, agla qadam | `STATUS.md` |
| Owner ke faisle (grep) | `docs/decisions.md` |
| Technical sabaq: masla -> hal (kaam shuru karne se pehle ek nazar) | `docs/lessons.md` |
| Setup, Cloudflare, Supabase online, DB commands | `docs/topics/dev-setup.md` |
| Login, roles, profile (code ka naqsha) | `docs/topics/auth-roles-profile.md` |
| Leads, brief, quote, discount, payment, order | `docs/topics/leads-quotes-orders.md` |
| Kharcha, shifts, office ke ghante | `docs/topics/costs-shifts.md` |
| UI style, motion, settings ka frame | `docs/topics/ui-motion.md` |
| Requirements, pages, schema, permissions, plan | `ArtsomeCreations-Codex-Prompt.md`, `docs/pages.md`, `docs/database-schema.md`, `docs/role-permissions.md`, `docs/superpowers/plans/` |
| Purani poori PROJECT.md | `docs/archive/` (kabhi poori mat parho, grep) |

## Progress batao (kam tokens)
- Task shuru karte waqt `STATUS.md` ke "Abhi ka kaam" mein 3-6 chhote qadam `[ ]` likho. **Task % = tick shuda / kul qadam. Overall % = Plan ke tick / kul.** Percent andaza se mat likho, sirf is ginti se.
- Sirf qadam khatam hone par **ek line**, har tool call par nahi: `[######....] Task 3/5 (60%) | Overall 2/7 (29%) | abhi hua: <chand lafz>`
- Waqt ka andaza mat do (AI ko nahi pata). Baqi kaam qadamon mein batao ("2 qadam baqi: test, commit").
- Owner bina AI ke dekhna chahe: `node scripts/progress.mjs`.

## Yaad rakhne ka nizam (zaroori)
- **Plan checklist:** owner ke saath jo plan chat mein tay ho, shuru karne se pehle `STATUS.md` ke "Plan" mein number ke saath likho. Har kaam khatam hote hi `[x]` tick lagao, foran, session ke end ka intezar na karo. Chat ruk jaye to agla AI pehla `[ ]` uthaye.
- **Kaam ke dauran** `STATUS.md` ka "Abhi ka kaam" block (4-5 lines) update karte raho, har chhote qadam ke baad. Limit kabhi bhi lag sakti hai.
- Discussion mein options hon aur faisla na hua ho to 1-2 line "Open sawal" mein likho, faisla hone se pehle.
- **Seekha hua (technical):** koi masla hal ho ya apni galti pakri jaye to `docs/lessons.md` mein ek line khud likh do (masla -> hal), poochhe baghair. Pehle dekho ke wohi pehle se to nahi. File 40 lines se kam rakho, duplicate jodo.
- **Owner ka faisla:** owner koi faisla approve kare ya galti par tok de to ek line `docs/decisions.md` ke liye propose karo (tareekh, faisla, wajah); owner "haan" kahe tabhi likho. Faisla badle to purani line mein "(badal gaya, ab ...)" likho, mitao mat.
- Koi cheez 3 dafa dohrani pare to is file ke "Kaam ke usool" mein promote karo. Is file ko 90 lines se upar na jane do; lambi tafseel topic doc mein.
- Limit ke qareeb ya kaam rokna ho to `/handoff` (Claude Code) chalao, ya wahi haath se karo: Plan ticks + STATUS block + WIP commit + agle AI ke liye message.
