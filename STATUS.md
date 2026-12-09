# STATUS (roz ka haal, chhoti rakho: 70 lines se kam)

Pehli dafa 9 Dec 2026 ko purani PROJECT.md se bani. Is ke baad har session mein update.

## Plan (tarteeb; kaam khatam hote hi foran `[x]`; naya plan chat mein tay ho to yahan likho)
(Ye tarteeb PROJECT.md ke "Baqi" se bani hai, 9 Dec. Owner se confirm karna baqi hai.)
- [ ] 1. 6b-3 ka asal accounts se online test (client upload, Accountant Received, PM auto assign)
- [ ] 2. 6b-3 baqi: "Send to sales" (PM se naya order), notifications (Sale Lead ko khabar)
- [ ] 3. 6b-3 baqi: brief mein reference images/videos upload, Leads Won tab mein project status
- [ ] 4. 6b-4: "New lead" form, lead source, invite link
- [ ] 5. 6b-5: Sale Lead team page (scorecard, targets, leads baantna, Lost review)
- [ ] 6. 6b-6: Reports (sources, lost reasons, pipeline)
- [ ] 7. Task 7: PM -> Artist -> tasks -> timer -> reviews

## Abhi ka kaam (overwrite karo, har chhote qadam ke baad)
- Task/branch: (khali: agla session bharega) Aakhri commit `a5455b3` (9 Dec): "Costs: a daily/weekly cost shows the right period".
- Ho chuka: shifts (8-9 Dec) online, main mein, deploy.
- Chal raha: kuch nahi likha.
- Qadam (naya task shuru karte hi 3-6 chhote qadam yahan likho, tick karte jao; % isi se):
  - [ ] (khali)
- Agla qadam: Plan ka pehla `[ ]` (owner se pehle confirm karo).
- Open sawal: koi nahi.

## Ho chuka (mukhtasar; tafseel `docs/topics/` aur `docs/archive/`)
- Tasks 1, 2, 3: requirements, plan, design preview, app skeleton.
- Task 4: Supabase local/online, login, roles, RLS, role switch (4a, 4b, 4c). **4d** (users page, role switch): owner ke PC par test ho raha tha; band account ka fix branch `claude/session-guard`. Ab ka haal owner se poochho.
- Task 5: Cloudflare deploy + Supabase cloud (2 Dec). CPU free hadd (10 ms) ke kinare par; launch se pehle dobara napna.
- Task 6a: leads, brief wizard, leads page, chat + brief panel.
- 6b-1: Studio settings (rates, access).
- 6b-2: quote (Salesperson), discount approval (Sale Lead), client quote card. Services + packages, Rates ek Price + Minimum, PKR/USD price lists, abroad markup. Online lag chuka.
- 6b-3: accept quote, advance (bank/wallet, TID, screenshot), Accountant `/payments`, PM auto assign, invoice. DB online. UI bana, nakli Supabase par screenshot se check.
- Studio settings frame (Services, Working hours, Payments, Access), phone menu, computer menu (5 Dec).
- Kharcha (6-7 Dec) aur Shifts (8-9 Dec): `/settings/costs`, `/settings/shifts`. Online migration lag gayi, main mein merge, Cloudflare deploy.

## Baqi kaam
- **Asal accounts se online test** (upload, Accountant, PM): abhi baqi.
- 6b-3 baqi: "Send to sales" (PM se naya order), notifications (Sale Lead ko khabar), brief mein reference images/videos upload, Leads Won tab mein project status, phone se screenshot bhejna (QR), bank email alerts se auto match, region ki auto price list ka asal test, gateway (baad mein).
- 6b-4: "New lead" form, lead source, invite link. 6b-5: Sale Lead team page (scorecard, targets, leads baantna, Lost review). 6b-6: Reports (sources, lost reasons, pipeline).
- Task 7: PM -> Artist -> tasks -> timer -> reviews -> help request (PM milestones, revision). Task 8: chat files, notifications. Task 9: final payment, delivery, refund, rating. Task 10: Phase 2 se 5.
- Services ke "kaam ke steps" (step | ghante | kis par) aur Kharcha ka agla hissa.
- Profile: photo upload; "Poori profile" page. Google login (Google credentials chahiye).
- Launch se pehle: custom SMTP + Confirm email ON, Site URL/Redirect URLs, Workers Paid vs VPS ka faisla, domain.

## Owner ke kaam (AI nahi kar sakta)
- `npm run db:test` apne PC par chalana (khaas tor par `13_shifts`, `11_costs_team`, aur wo files jo "owner PC par chalani hai" likhi thi: `02`-`05`). Kuch files stand-in/online par pass hui, asal Postgres par check owner ka baqi hai.
- Settings > Rates mein Pakistan PKR rates bharna; Settings > Payments mein tareeqe add karna; asli rates; shifts ka live test.
- Local `git pull` ruke to: `git restore package-lock.json`, phir pull, phir `npm ci`.

## Open sawal
- Abhi koi nahi likha. (Naya sawal aaye to yahan 1-2 line, faisla hone se pehle.)
