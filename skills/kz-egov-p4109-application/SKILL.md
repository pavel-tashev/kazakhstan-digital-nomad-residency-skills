---
name: "kz-egov-p4109-application"
description: "Old online route (before 14 December 2026) for the Kazakhstan Digital Nomad ВНЖ: the egov.kz P41.09 application. Use for people who already filed there (status, fee, problems) and as a source of form-filling hints. New applications: kz-con-rpp-application."
---

# eGov P41.09 — online application for permanent residence (IT specialists / Digital Nomad)

> **Old procedure.** Since 14 Dec 2026 Astana Hub takes new applications in person at the ЦОН: use `kz-con-rpp-application`. Do not start a new eGov application unless the curator confirms it in writing. Keep this skill for people who filed earlier and for the data hints in step 2.

Companion to `kz-vnzh-dnr-roadmap`. Use when the person holds the ходатайство. Prerequisites from `kz-ecp-and-egov-access`: ИИН, personal ЭЦП (.p12 GOST), NCALayer, phone in БМГ.

## Division of labour (non‑negotiable)
- The person logs in with ЭЦП and types the key password. The agent never sees or types it.
- The person clicks payment and pays. The agent never pays.
- The agent may fill fields via browser control, and asks before every irreversible click (Подписать, Отправить, Оплатить).
- No browser control → produce a field‑by‑field answer sheet and guide with screenshots.

## Step 1 — prepare files (PDF only, short Latin file names, no Cyrillic/special characters)
- Photo 3.5×4.5: portrait, white/plain background; the image must fill 100% of the page (not a small photo on A4); ≤100 KB.
- Passport: first page (photo + data); valid ≥6 months; non‑Russian passports need translation + notarization; ≤5 MB.
- Criminal record: wet seal/signature, ≤6 months old; apostille + translation for non‑Russian; country of citizenship + country of residence if lived there long; ≤5 MB.
- Ходатайство PDF; ≤5 MB.

## Step 2 — collect all data before opening the form
The portal logs out after ~15 min idle and loses entries. Collect into one confirmed sheet:
- Identity: names Latin + Cyrillic; DOB; country of birth (modern name, e.g. Russia not USSR); citizenship (previous/dual if any); nationality = ethnicity (e.g. «Немец»); sex; name changes (old name, reason, date).
- ИИН certificate: number, date, issuer «МВД Республики Казахстан», place (ЦОН address, or «на портале электронного правительства»).
- Passport: country, number, series («не имеет»), dates.
- Marital status + certificate/decision number, date, issuing body/court, place.
- Relatives (parents, spouse, children): name, DOB, address; unknown → «сведений не имею».
- KZ address as in the register (region › district › street type/name › house › flat) — from the landlord's consent/РКА; mobile.
- Work and education since school, chronological, no gaps (dates, organisation, position/programme, address). Reuse the stage‑1 timeline; list only what the person confirms.
- Previous applications for citizenship/residence; criminal record («Нет» + statement «Не был осужден, вступившим в законную силу Приговором суда…»).
- Traps reported (Oct 2026): ИИН certificate date is the issue date, not the birth year; passport «серия» = short part (often 2 digits), «номер» = long part — easy to swap; nationality is self‑identification («Неизвестно» allowed); family = parents, children, full siblings and spouse — including abroad, estranged or deceased (cousins no), each with full address; previous applications «Не обращался» (an РВП does not count); address = the address of the future owner's consent (it fixes the district; no hotels).
- Work/education: chronology from school with no gaps longer than ~3 days — fill gaps with rows like «Фрилансер, разработка программного обеспечения» or «Не работал» + address; no abbreviations; only official employment; an ИП (sole proprietorship) is its own row and foreign clients served through it are not separate employers; no income fields; address on every row; dates from documents.
- Astana Hub guide (mid‑2026), details often missed:
  - Relatives: ex‑spouses, grandparents, aunts and uncles are not listed. Deceased relatives are: add the date of death, and the place of burial instead of an address. Addresses in full without abbreviations; add «(частный дом)» for a private house.
  - Remote jobs: position = «удалённо, <должность>, <компания>»; address = where the person lived at that time.
  - Applying from abroad: enter the planned address in Kazakhstan. Address (РКА) not found in the picker → Astana Hub curators.
- Rule: fill everything in Russian/Cyrillic; leave English‑language fields empty unless the form forces them.

## Step 3 — log in and open the service
1. Disable unneeded browser extensions. Start NCALayer. Log in at egov.kz with ЭЦП.
2. Open https://my.egov.kz/#/ in a second tab (keeps the session alive during long filling).
3. Search «Выдача иностранным IT‑специалистам разрешений на постоянное проживание» (P41.09 / 009pass_mvd) → «Заказать услугу онлайн».
4. Migration authority: Astana or Almaty — must match the city in the ходатайство.
5. NCALayer problems → troubleshooting in `kz-ecp-and-egov-access`.

## Step 4 — filling (browser agent notes)
The form is AngularJS; DOM value changes must reach the scope:
- Text: set value, then `angular.element(el).triggerHandler('input')` and `'change'`.
- Dropdowns: component isolate scope (`showChoices()`, `chooseModel.select(key)`) or click the visible option; verify the label.
- Dates: field scope `proc(value)` inside `$apply`; dates stored in arrays (work rows, relatives) must be JS `Date` objects — strings show «NaN.NaN».
- Address picker: city › district › street via the component, then house/flat, then its save action.
- Relatives and work history: modal add → fill → save, one row at a time; verify the table after each.
- Duplicated rows in the form table: the Astana Hub guide advises not to delete rows that are already saved; check the generated PDF instead (step 5).
- Read the whole model back and compare with the confirmed sheet before submit.
- If the agent cannot see the person's tab, ask them to open egov in a tab the agent controls and log in there.
- Common traps: legal status «Иностранец»; nationality ≠ citizenship; passport series «не имеет».

## Step 5 — payment, signing, upload
1. «Оплатить»: 17 300 ₸ (4 МРП 2026), КБК 108126, КНП 911 — the person pays by card. «Техническая ошибка» happens; reload and retry (data may need re‑entry).
   - Kazakh cards and e‑wallets work; Russian cards do not.
2. Download PayCheck.pdf and the generated application PDF.
3. Sign with ЭЦП (person types password; several prompts are normal).
   - Nothing happens after signing: refresh the status and sign again; still nothing → curators. The анкета is generated within a few minutes.
4. Upload the generated анкета + receipt (merge into one PDF if one slot; pypdf) — the receipt as the last page. A missing receipt is the most frequent reason for suspension. No handwritten signature needed.
   - Generated PDF shows duplicated rows or «undefined»: curators allowed editing it — download, delete (not white‑out) the duplicates, attach the receipt, then sign.
   - Practice: send a screenshot of the анкета to the Astana Hub manager/curator before signing if unsure.
   - One file ≤5 MB. Tick both consent boxes; sign again if the system asks.
5. Submit → «Запрос поступил в государственный орган!». Save the request № and screenshots.

## Step 6 — after submission
- If the request is suspended/returned: «На редактирование» rarely helps in Almaty; via the curators cancel, refile and pay again; refund the old fee later (справка «услуга не оказана» from migration → application at cabinet.salyk.kz, ~3 weeks; or the канцелярия route in `kz-vnzh-dnr-roadmap`). Never keep two applications open at once.
- Suspended or rejected: the Astana Hub guide says not to rework the request alone; describe the case to the curator first. Ask before paying twice: the guide says curators can transfer a fee already paid to a new request. Refund requests can also go through otinish.kz.
- Official guide: after preliminary approval there are 30 calendar days to complete the in‑person stage in Kazakhstan.
- Status: https://egov.kz/services/P41.09/?request-number=<N>#/declaration/4//<N>; messages: my.egov.kz → Входящие. Unchanged status is normal; wait for the inspector's call (up to 45 days by law).
- Stay in Kazakhstan and keep the phone reachable.
- Print анкета + receipt for the folder (bank stamp optional).
- If Astana Hub asks for data via a form (passport, request №, ИИН, dates, status, receipt, ходатайство), fill it from saved files and cross‑check each value.

## Agent toolkit
- Browser control in the person's logged‑in session; file access to the prepared PDFs and CV; PDF tools (merge, compress photo ≤100 KB).

## When stuck — escalation
1. Portal error / payment failure → 1414 (voice). Astana Hub cannot fix eGov.
2. What to enter → participants' channel (video guide on the анкета) and comment threads.
3. Status after 45 days → bot «DNR/DNV support» / info@astanahub.com (official query). Full list in `kz-vnzh-dnr-roadmap`.