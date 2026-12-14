---
name: "kz-b8-stay-visa"
description: "Keep a ВНЖ applicant legal in Kazakhstan while the decision is pending: apply for visa B8 at the district migration police — forms, fee, scripts, fallbacks, extension."
---

# Visa B8 — legal stay during the ВНЖ review

Use when a person has handed in ПМЖ/ВНЖ documents (has the acceptance talon) and their visa or visa‑free stay ends before the decision. Companion to `kz-vnzh-dnr-roadmap`. Facts from Almaty, Dec 2026 (Алмалинский district); other districts/cities have their own office and УГД requisites.

## Urgency
- Start ≥10 days before the stay ends (processing ~10 days; passport is held).
- Never let the person overstay: fine, expulsion, ban — ends the ВНЖ case.

## What B8 is
- «Виза для постоянного проживания», issued inside Kazakhstan by the district migration police to ПМЖ applicants. Single entry, up to 90 days; extendable via «Заявление на продление визы B8».
- Clerks may not understand «документ для пребывания». Always say «виза B8».

## Where (Almaty example)
- Отдел миграционной полиции УП Алмалинского района, ул. Карасай батыра 109А, окно 5; weekdays, lunch ~13:00–14:30; go in the morning.
- A different building from where originals were handed in on the old route (ОМС, Толе би 273А). The inspector often writes the address on the fingerprint certificate.
- Forms and checklist: https://new.wpk.kz/migration_almaty (English /migration_almaty_en) → «Выдача виз». The police hand out this QR; nothing is submitted online — download, fill, print, bring.

## Official list (+ additions)
1. Заявление на выдачу визы B8 (template) — 2 copies, signed.
2. Passport original.
3. Passport copy (notarized copy with translation incl. visa page is fine).
4. Визовая анкета, filled, photo glued, signed.
5. Справка о дактилоскопии (copy accepted if the original stayed with ОМС).
6. Fee receipt.
7. Photo 3.5×4.5.
Add: ПМЖ talon (original + copy) — the legal basis. If the person applied at the ЦОН (since 14 Dec 2026), bring the acceptance paper from the ЦОН; not tested yet whether it is accepted, so ask the migration police early. Also copy of the owner's consent in case they ask about the host.

## Filling the заявление
- Header as in the template (head of the city migration directorate); applicant in Cyrillic genitive + Latin in brackets, DOB, citizenship, passport №, ИИН, address exactly as in the consent (incl. building fraction), mobile, РКА (from the consent).
- Body: «Прошу Вас выдать визу В8 сроком на 90 дней в связи со сдачей документов для оставления на постоянное место жительство в Республике Казахстан» + date of talon + current visa expiry.
- «Принимающая сторона»: the owner (name, DOB, ИИН, address, mobile, consent date/registry №) — from the consent; ask only for the owner's phone.
- Signature and date by hand.

## Filling the визовая анкета (2 pages, block capitals)
- 1–7 identity, sex, DOB boxes, place of birth, citizenship; 8 marital status; 9 spouse.
- 10 permanent address (KZ) + phone; 11 profession/education/position; 12 workplace, address, phone.
- 13 passport ordinary, number, dates, authority; 14 Нет; 15 previous visits Да + periods/purpose; 16 refusals Нет.
- 17 purpose «ПОЛУЧЕНИЕ РАЗРЕШЕНИЯ НА ПОСТОЯННОЕ ПРОЖИВАНИЕ (ВИЗА B8)» — no separate category box.
- 18 host = the property owner, not Astana Hub (no invitation exists; naming it makes officers look for one).
- 19 city; 20 first entry point = where the person last entered KZ (past); 21 temporary address with РКА; 22 own funds; 23 insurance; 24 transit Нет.
- 25 start date chosen by the person, end = start + 89 days counted inclusively (e.g. 01.02.2027 → 01.05.2027); officer sets final dates. 26 single entry.
- Photo on page 1; date/place + signature on page 2; leave official boxes empty; corrections: strike once + initial.
- The downloaded form is a scan: overlay text with reportlab + pypdf at measured coordinates, render to PNG, check each line/box, adjust, re‑render.

## Fee
- 7 МРП single = 30 275 ₸ (2026; multiple 30 МРП = 129 750 ₸). Same КБК/КНП as the ВНЖ fee.
- Almaty Алмалинский (from the template page — re‑check):
```
Госпошлина за выдачу однократной визы (B8)
Получатель: УГД по Алмалинскому району г. Алматы
БИН 910740000153 · ИИК KZ24070105KSN0000000 · БИК KKMFKZ2A · КБЕ 11
КБК 108126 · КНП 911
Сумма: 30 275 тенге
Плательщик: <ФИО>, ИИН <…>
```
- Easiest: Kaspi branch cashier with this block; ask for a stamped receipt. In the Kaspi app it hides under Налоги / Другие платежи в бюджет. The agent never pays.

## Scripts
```
Здравствуйте! Я хотел(а) бы оформить визу B8 — она нужна мне до завершения процедуры получения ВНЖ. Документы на ПМЖ сданы <дата>, вот талон. Виза <тип> истекает <дата>.
```
```
Какое окно принимает заявление на визу B8? Когда и где забрать паспорт? Можно расписку о приёме паспорта?
```
- If blocked: «Могу я поговорить с начальником отдела?»; bring a Russian‑speaking friend; ask the participants' chat which window others used.

## After submission
- Passport held ~10 days; the person may stay. Carry the notarized passport copy, talon, fee receipt; ask for a written passport receipt.
- On pickup check: category B8, entries 01, validity, name/passport №. Photograph; log the end date; the landlord re‑files the arrival notification for the new visa.
- Decision not in ~10 days before B8 ends → extension at the same window.

## Fallback if B8 is refused
- Written заявление to the head of the district migration service citing п. 19 Правил въезда и пребывания иммигрантов (ПП РК № 148 от 21.01.2012): ПМЖ applicants get a temporary residence permit for the review period, ≤90 days. Include application date, talon, ходатайство №, eGov №, visa expiry; attachments; 2 copies; «принято» + date on the person's copy. If refused at the window, file it at the police department's канцелярия.

## Agent toolkit
- Browser (wpk.kz template page, requisites) or screenshots/downloads.
- DOCX/PDF fill, PDF overlay (reportlab + pypdf), render to PNG.
- Calendar/reminders: pickup date; B8 end minus 10 days.
- File access for the consent, talon and fingerprint certificate.

## When stuck — escalation
1. Participants' channel: which window/officer issued B8 to others.
2. Astana Hub bot «DNR/DNV support», info@astanahub.com (cc support@), 1818, WhatsApp +7 777 522 02 47 — especially if the office demands documents not on the programme list.
3. Lawyer if the stay ends in <5 days with no visa/РВП in hand.