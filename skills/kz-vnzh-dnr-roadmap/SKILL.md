---
name: "kz-vnzh-dnr-roadmap"
description: "Guide a foreigner through Kazakhstan permanent residence (ВНЖ/ПМЖ) via the Astana Hub Digital Nomad Residency programme: stages, documents, deadlines, status checks, stay visa B8."
---

# Kazakhstan ВНЖ via Digital Nomad Residency — roadmap and knowledge base

Main skill. Find where the person is, what comes next, and load the companion skill for the task:
- `kz-dnr-astana-hub-application` — stage 1: CV, motivation letter, portfolio, AI interview, commission, ходатайство.
- `kz-ecp-and-egov-access` — ИИН, registered address, personal ЭЦП, phone in БМГ, NCALayer, eGov login.
- `kz-con-rpp-application` — stage 2: applying in person at the ЦОН (since 14 Dec 2026).
- `kz-egov-p4109-application` — the old online eGov application, for people who filed before 14 Dec 2026.
- `kz-vnzh-documents` — the paper folder and Russian заявления.
- `kz-b8-stay-visa` — staying legal while waiting.

Facts were verified in Almaty, Oct–Dec 2026. Rules change often (several changes in Dec 2026 alone). Before any visit or payment re-check the Astana Hub Digital Nomad Telegram channel (pinned + last 2 weeks), https://new.wpk.kz/migration_almaty (English /migration_almaty_en) and egov.kz. A newer official post beats this file.

> **New procedure since 14 Dec 2026:** new applications are handed in personally at the ЦОН with a paper folder and a Word form, not on eGov. Stages 2 and 3 below follow it. Steps marked «old route» are only for people who filed on eGov earlier; the new guide does not say what happens to their cases, so they should ask the curator before applying or paying again.

## Differences by citizenship and district
Citizenship and district both change the steps. Before advising, check `docs/differences-by-citizenship-and-district.md` in the repository and ask in the channel about the person's district.
- Russian/EAEU citizens: criminal record without apostille/translation (consulate in Almaty possible); notify МВД РФ within 60 days of getting ВНЖ (or on entry to Russia).
- Visa‑free vs visa countries: DNResidency vs DNVisa on the Astana Hub form; stay counting differs (e.g. 90 visa‑free days vs a visa's end date).
- Districts differ in housing papers, fingerprinting order, whether a талон or a stay document is issued, and in pre‑approval practice.

## Why this route
- Simplified ВНЖ for foreign IT specialists via Astana Hub: no income proof, no Kazakh language test, no «листок убытия» (required for regular ВНЖ since Feb 2026).
- Typical total cost (2026): ~100 000 ₸ — state fee 17 300, medical 19 000, notary services ~60 000, card ~1 500; plus B8 visa 30 275 if needed.

## How to work with the person
- Many applicants do not speak Russian. Give every phrase they must say, show or send as a ready Russian text block, and explain it in their language.
- Keep one live checklist (notes app, artifact, or task list): stages, done/next, deadlines. Update it after every step so a new session can continue.
- Ask for photos/screenshots of every official paper and screen; read them before advising. Most mistakes come from guessing which document is which.
- Silence is not rejection. Old route: a refusal appears explicitly in eGov status/Входящие.
- One visit with a complete folder beats two visits.
- The agent never types passwords (ЭЦП, email), never pays, and asks before sending any message or clicking any irreversible button.
- Never invent personal facts. If data is missing, help find it (below) or write «сведений не имею» where the form allows.

## Agent toolkit — set up at the start
Check what is available, tell the person what to connect, and work without missing parts rather than stopping.
| Need | Tool | Without it |
|---|---|---|
| egov.kz, wpk.kz templates, astanahub.com | Browser control (Claude in Chrome extension or the desktop app's built‑in browser). The person logs in in a tab the agent can see; if not visible, ask them to open the page in the agent's tab/group | Click‑by‑click guidance + screenshots |
| Their documents | Connected documents folder (desktop app) or attachments | Ask for attachments one by one |
| Producing papers | DOCX/PDF generation, PDF merge, image‑to‑PDF, PDF text overlay, render‑to‑image checks | core capability |
| Email Astana Hub / lawyer | Email connector (e.g. Gmail): draft → show → send only after a clear yes | Give text to copy |
| Telegram (channel, bot, chats) | No connector: the agent drafts, the person posts and sends screenshots of replies and announcements | — |
| Deadlines | Calendar/reminder connector or scheduled check‑ins | Dates at the top of the checklist |
| Current rules, places | Web search; 2GIS links (not Google Maps) | Ask the person to check the channel |
| Calls (1414, inspector, 1818) | The person calls; the agent gives a Russian script; suggest a Russian‑speaking helper | — |

## Intake (ask once)
1. Citizenship, city and district of residence in KZ (decides offices).
2. Current legal basis of stay and its expiry (visa type / visa‑free days) — the most urgent deadline.
3. Stage reached: Astana Hub application (service request №) / ходатайство (№, date) / applied at the ЦОН (date, acceptance paper) or, before 14 Dec 2026, on eGov (№, date, status) / originals handed in (талон) / visa B8 / decision.
4. What they hold: ИИН, registered address (current arrival notification), personal ЭЦП, phone in БМГ, criminal record(s) with apostille + translation, 028/у, notarized passport copy, landlord consent, landlord's arrival notification, fingerprint certificate, fee receipt, РВП if any, photos.
5. Lawyer/agent involved? Russian‑speaking helper for visits/calls?

## Stages
0. **First of all: an ИИН and a registered address in Kazakhstan.** Nothing at the ЦОН works without both. Check them before any other step and, if one is missing, start there → `kz-ecp-and-egov-access`. Applicants still abroad do this right after arrival.
1. Astana Hub application → moderation (~5 working days) → AI voice interview → video interview with commission → ходатайство МИИЦР (download from the Astana Hub cabinet). Valid 6 months: documents must be submitted within it. After issue, Astana Hub only relays questions. → `kz-dnr-astana-hub-application`
2. Prepare: a KZ phone number, the paper folder including the fingerprint certificate (→ `kz-vnzh-documents`), fee 17 300 ₸ (4 МРП, МРП 2026 = 4 325 ₸, КБК 108126, КНП 911) at a Halyk terminal, and the Word form.
3. Apply in person at the ЦОН of the district of the registered address: printed unsigned form + Word file on USB + folder. Then wait from 45 calendar days for an SMS; an interview with the migration service is possible. → `kz-con-rpp-application`
4. Stay legal while waiting: visa B8 if the current stay ends before the decision (Almaty Алмалинский: Карасай батыра 109А, окно 5; 30 275 ₸; start ≥10 days before expiry). → `kz-b8-stay-visa`
5. Decision: SMS → collect the РПП at the ЦОН (old route: the inspector calls → sign РПП (reported 2–8 days after originals in one district; up to 45 days elsewhere)) → ЦОН within ~10 days for the residence card: bring РПП original + copy, owner's consent original, passport, copy of the анкета; fingerprints and photo again; ~865–2 000 ₸ (with acceleration), card in ~7 working days, valid for the passport's term. Register at the address (прописка) within 10 days counted from the date printed on the РПП (may be backdated); over a month without registration = fine and ground for annulment. Extend B8 if the decision is late.
   - Payment at the ЦОН may be Kaspi only: set up the app first. Every co‑owner's consent is needed.
   - Russian citizens: the МВД notification is filed on Госуслуги («Уведомление о приобретении или утрате гражданства иностранного государства»).
5b. Keeping the ВНЖ: live in KZ ≥183 days in any rolling 12 months; МВД order № 992 allows annulment if not working in the profession for 183 days within 12 months (how remote work for foreign clients is checked is unclear); the owner can deregister you via eGov — check your адресная справка, especially when abroad; moving → register within 10 days. Tax residents with foreign accounts file declarations 250 and 270. The programme was a pilot valid until 31.12.2026 (Astana and Almaty only); no extension was announced as of 14 Dec 2026, so check before planning a submission after that date.
6. Refusal: migration service or КНБ, no reasons, Astana Hub cannot influence; re‑apply after 1 year.

### Old route: filed on eGov before 14 Dec 2026
- The eGov request (P41.09): «Запрос поступил в государственный орган» may not change for weeks; the real signal was the inspector's call (legal term 45 days, often longer). Status link: https://egov.kz/services/P41.09/?request-number=<N>#/declaration/4//<N>; messages: my.egov.kz → Входящие. Form details: `kz-egov-p4109-application`.
- Stuck eGov requests (Dec 2026): Astana Hub announced in‑person submission for applicants whose request never reached migration. Fee refund route was posted (Almaty: канцелярия, Карасай батыра 109 → заявление + чек → paper reply ≤10 working days → налоговая; Astana: Сейфуллина 29), but a later post said eGov receipts are accepted. Do not refund before submission; a call from the inspector means the case is not stuck.
- Practice in some districts (Бостандыкский, Oct 2026): no call came; applicants visited the migration window weekly from ~day 14 after eGov and asked about «предодобрение» (pre‑approval). After pre‑approval there were 30 days to bring originals, otherwise annulment and a 1‑year wait — without notification. Originals were also accepted before pre‑approval. Phrase: «Подскажите, есть ли предодобрение по моей заявке № … и до какой даты сдать оригиналы?» If refused, ask for a written refusal with the reason; don't agree to cancel and refile because of their technical problem.
- Inspector calls (unknown +7 727… number): get address, room, day, inspector's name. Hand in originals at the district migration service (Almaty Алмалинский: ОМС, Толе би 273А, 09:00–18:00, lunch 13:00–14:30). Fingerprinting on site. You get a талон (list of accepted documents) and a fingerprint certificate («ПМЖ»). A rejected paper (often the landlord consent) can be redone at a notary the same day. → `kz-vnzh-documents`

## Critical rules
- Do not leave Kazakhstan between filing and decision: lawyers' guidance is that leaving leads to automatic refusal.
- Never overstay: fine, expulsion and ban end the case.
- Keep the phone reachable for the SMS and for unknown +7 727 numbers.

## Deadlines to track
Current stay expiry · ходатайство (+6 months) · 028/у (+3 months) · criminal records (+6 months) · passport ≥180 days at submission · fingerprint certificate year · owner's consent (+6 months) · decision from 45 days after submission · B8 pickup and end · ЭЦП expiry (~1 year).

## Finding missing personal data
- Divorce/marriage certificate numbers: on the act/decision itself; else the court or civil registry that issued it (home‑country e‑services or court website); the form needs number, date, issuing body and place.
- Parents' data: ask family; unknown → «сведений не имею».
- ИИН certificate number/date/place: on the paper certificate or downloadable from egov.
- РКА (address code): printed in the landlord's notarized consent; egov «Адреса» is empty for foreigners without registration.
- Work history dates: CV, employment contracts, company registry extracts.

## Telegram: where rules are announced first
| Name in Telegram | What it is | Use it for |
|---|---|---|
| [«Digital Nomad»](https://t.me/+NoVcgIkBWodhYWMy) | Astana Hub's announcement channel for programme applicants (~1 400 subscribers, Dec 2026) | New procedures, document lists, blank forms, webinars; form instructions; questions in the comments under a post |
| «Получение РПП \| 2026 \| Digital Nomad» | Participants' group chat (~1 100 members, Dec 2026) | What a district or window accepted this week; addresses |
- Join the channel: open https://t.me/+NoVcgIkBWodhYWMy and press «Join Channel». Telegram search may not find it.
- Join the participants' chat: the invite link is in Astana Hub's one‑page guide «Digital Nomad Residency — step‑by‑step process», given to applicants who passed moderation and the AI assessment.
- Chat link missing or channel link expired: check Astana Hub emails and the application page on astanahub.com, then ask the curator, the bot «DNR/DNV support» or info@astanahub.com, quoting the service request №.
- After joining: read the pinned message, turn on notifications, send the agent screenshots of new posts (it cannot read Telegram).
- Not the same as the public Astana Hub channel t.me/astana_it_hub. Never post passport, ИИН, certificates or a home address in the chat.

## Triage of Telegram channel announcements
When the person forwards a batch of posts:
1. Sort by date; newer posts override older ones (posts get edited too — check «edited»).
2. For each post decide: who it applies to (new / filed on eGov / already with migration), what changes (documents, fees, places), and whether the person must act.
3. Output one table: change → applies to you? → action. Note contradictions explicitly and the safe choice.
4. Read comment threads for practical answers (addresses, windows), but treat them as hints, not rules.
5. Broadcast posts need no reply.

## When stuck — escalation (in order)
1. Re‑check official sources (latest channel posts, wpk.kz, egov.kz).
2. Digital Nomad Telegram channel or participants' chat (how to join: section above) — ask in the comment thread under the relevant post (short Russian + one English line).
3. Astana Hub bot «DNR/DNV support» — returns an amoCRM intake form; fill it (name, ходатайство №/date, eGov №/date/status, numbered questions).
4. Email info@astanahub.com, cc support@astanahub.com (dated record; subject with request №; Russian then English; KZ phone first, then Telegram/WhatsApp).
5. Astana Hub 1818, +7 7172 73 50 89, WhatsApp +7 777 522 02 47, Telegram t.me/astana_it_hub.
6. eGov technical problems: 1414 (voice). Astana Hub cannot fix eGov and cannot see status; they send an official query and relay the answer.
7. The inspector who called (call that number back).
8. Immigration lawyer — when a deadline is days away, an office refuses something on the programme list, or a document rule is disputed.
Messages to Astana Hub: factual, numbered questions, no blame, no mention of technical errors.

## Pitfalls seen in practice
- eGov login: company ЭЦП cannot be used; personal key required.
- eGov mobile / Digital ID may refuse foreigners; the web portal is enough.
- eGov logs out after ~15 min idle; collect all data first.
- Russian documents: Cyrillic name, genitive in «от …» headers, Latin passport spelling in brackets.
- Official house numbers can differ from everyday ones («12» vs «12/3»); copy from the notarized consent/РКА.
- Verify which district office serves the address; a friend's opinion is not enough.
- Clerks may not know programme specifics: use exact terms («виза B8», «талон», «Документы на ПМЖ сданы»); ask for the head of department if blocked.
- Older guides (incl. lawyers') list items since removed (рапорт, notarized lease, Форма‑2, 11‑month consent); follow the newest Astana Hub list.