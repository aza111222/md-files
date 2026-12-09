# Kaise lagana hai (10 minute)

Repo ke andar kuch delete nahi hota. Purani poori PROJECT.md `docs/archive/` mein jyon ki tyon jaati hai.

## 1. Pehle local folder taza karo
PowerShell mein project folder (`D:\aza\Project Management System`):
```powershell
git status
git restore package-lock.json   # sirf agar pull isi wajah se ruke
git pull
```
(Local folder purana tha: repo ki PROJECT.md 55 KB hai, aap ke paas 18 KB wali thi.)

## 2. Zip ki files project folder mein daalo
Zip ko project folder mein extract karo, "replace" (overwrite) chunna. Ye `AGENTS.md`, `CLAUDE.md`, `PROJECT.md` badlega aur nayi files jodega (`STATUS.md`, `docs/decisions.md`, `docs/lessons.md`, `docs/topics/`, `docs/archive/`, `.claude/commands/handoff.md`, `scripts/handoff-tail.mjs`, `scripts/progress.mjs`).
`global/CLAUDE.md` aur `INSTALL.md` project mein mat rakho, wo is zip ke liye hain.
```powershell
Add-Content .gitignore "`n.handoff/"
```

## 3. Global file (Claude Code har project mein parhta hai)
Pehle dekho pehle se kuch hai ya nahi:
```powershell
Get-Content "$env:USERPROFILE\.claude\CLAUDE.md"
```
Khali/nahi hai to `global/CLAUDE.md` wahan copy kar do. Kuch hai to dono ko milao (ya mujhe paste karo, main mila dunga).

## 4. Check
Claude Code kholo aur likho: `AGENTS.md aur STATUS.md parho, aur bataao agla qadam kya hai.` Wo STATUS ka Plan batana chahiye.

## 5. Commit (apni marzi se)
```powershell
git add -A
git commit -m "Docs: split PROJECT.md into AGENTS/STATUS/decisions/lessons/topics, add /handoff"
```

## Roz kaise chalana
- Naya chat/AI: neeche wala "pehla message" paste karo (ya `/handoff` ka bana hua message).
- Kaam rukne wala ho: Claude Code mein `/handoff`. Dusre AI ko wahi kaam batao: "STATUS ka Plan tick karo, Abhi ka kaam bharo, agle AI ke liye message likho."
- Percentage dekhna ho (AI ke baghair, zero tokens): `node scripts/progress.mjs`. AI bhi qadam khatam hone par ek line mein batayega.
- Gemini/ChatGPT web chat se kuch seekha: chat ke aakhir mein "is chat ka seekha hua ek line mein likho" aur wo line `docs/lessons.md` mein paste.

```
Repo: https://github.com/aza111222/Artsome-Creations
AGENTS.md aur STATUS.md parho. Sirf STATUS ke "Agla qadam" par kaam karo.
Koi aur page ya feature shuru mat karo. Kuch samajh na aaye to poochho, andaza mat lagao.
Kaam ke dauran STATUS ka Plan tick aur "Abhi ka kaam" update karte raho.
```

## Optional (baad mein): `handoff-tail.mjs` automatic
Haath se: `node scripts/handoff-tail.mjs` (aakhri 20 messages `.handoff/last-session.md` mein, zero tokens). Automatic karna ho to Claude Code ka "Stop hook" lagta hai (har jawab ke baad chalega). Iski settings Claude Code ke docs se check karni hongi, is liye zip mein nahi dali.

## Maine nahi chheda
- `ArtsomeCreations-Codex-Prompt.md` aur `docs/requirements.md` (dono ek jaisi hain; framecraft skill, AGENTS aur plan inhe naam se refer karte hain, to ek hatane se pehle woh references badalne honge).
- `.agents/skills/`: `gsap-*` (7 skills) sirf landing ke liye hain. Har skill ki description har session mein context mein jati hai; Phase 3 tak hata sakte ho. Ye aap ka faisla.
- `docs/pages.md`, `database-schema.md`, `role-permissions.md`, plan: purane ya "proposed" hain (schema mein asal naam `leads`, `lead_briefs`, `service_types` wagera nahi). Agla qadam inhe update karna hai.
