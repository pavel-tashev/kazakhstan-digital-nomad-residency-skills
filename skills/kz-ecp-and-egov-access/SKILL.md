---
name: "kz-ecp-and-egov-access"
description: "Help a foreigner in Kazakhstan get an ИИН, a personal ЭЦП digital signature, a phone in the БМГ, and working egov.kz login with NCALayer — including troubleshooting."
---

# ИИН, ЭЦП and eGov access for foreigners (Kazakhstan)

Used on its own by any foreigner who needs state e‑services, and as a step of the ВНЖ route (`kz-vnzh-dnr-roadmap`). Facts from Almaty, 2026; re‑check on egov.kz and pki.gov.kz before a visit.

> Since 14 Dec 2026 the ВНЖ application goes through the ЦОН on paper, and its guide asks for the ИИН but not for an ЭЦП or eGov login. Get the ИИН and phone first; the ЭЦП is still useful for other e‑services and for checking an old eGov request.

## Goal state
1. Active ИИН with up‑to‑date passport data.
2. KZ mobile number registered to that ИИН in the БМГ (mobile citizens base).
3. Personal ЭЦП (.p12, GOST) with a known password, backed up.
4. NCALayer installed; egov.kz login with ЭЦП works.
Check what the person already has before sending them anywhere.

## ИИН
- Issued or updated at any ЦОН with the passport. A new passport → update the ИИН record first.
- Passport translation: for non‑Cyrillic passports ЦОН usually wants a notarized Russian translation of the passport. A KZ notary does copy + translation + certification in one visit; the same notarized copy is reused later (migration folder, B8 visa) — make it cover the photo page and the current KZ visa page.
- After an update, wait ~1 working day before applying for the ЭЦП; same‑day may be refused.
- Keep the ИИН certificate (Свидетельство о регистрации ИИН): its number, date, issuer and place are asked in the ВНЖ application form.

## Kazakh bank card
- Open a Kaspi (or Halyk) card early: eGov payments need a Kazakh card, the ВНЖ fee can be paid at a Halyk terminal, and Kaspi is used for most later fees.

## Phone in the БМГ
- At the mobile operator's office (passport + ИИН) or a ЦОН. A SIM in the person's name may still be unlinked.
- Check: egov.kz profile shows the phone; SMS codes arrive.
- 1414: call by voice; SMS to 1414 often gets no reply.

## Personal ЭЦП
- Must be personal. A company key (ТОО director) does not work for personal services such as ВНЖ.
- At a ЦОН: passport + active ИИН (+ phone in БМГ). Usually same day. The person sets the password and stores it safely.
- Output: one GOST .p12 (e.g. GOST512_…p12), used for both login and signing; a separate AUTH_RSA file may not exist — fine.
- Back up the .p12 in two places. Don't install it on iPhone as a "profile".
- Validity usually 1 year; record expiry.

## NCALayer and egov.kz login
1. Download NCALayer from pki.gov.kz only, install, start (menu bar/tray).
2. egov.kz → Войти → ЭЦП → choose .p12 → password.
Troubleshooting, in order:
- Nothing happens: the NCALayer dialog is behind the browser (⌘‑Tab / Alt‑Tab); close duplicate NCALayer windows.
- WebSocket error / code 1006: open https://localhost:13579 in the same browser, accept the certificate (Advanced → Proceed), reload egov. If 127.0.0.1:13579 works but localhost doesn't, this is the fix.
- Still failing: quit and restart NCALayer; disable browser extensions; try Chrome.
- «Ключ не найден» / certificate errors: wrong file, or a company key.
- Logout after ~15 minutes idle: keep my.egov.kz open in a second tab; prepare data first.

## eGov mobile / Digital ID
- Often fails for foreigners («данные по ИИН не найдены»). The web portal with ЭЦП is enough; don't spend days on the app.

## Useful eGov places
- my.egov.kz → Досье (ИИН, documents, phone, addresses), Входящие (replies/decisions).
- Free with ЭЦП: KZ справка о несудимости; адресная справка (РКА only if registered).

## Rules for the agent
- Never ask for, see or type the ЭЦП password.
- With browser control: the person logs in first in a tab the agent can use; ask before each submit/sign.
- Russian phrases for the ЦОН / operator:
```
Здравствуйте! Мне нужно получить личную ЭЦП (физического лица). Я иностранец, вот паспорт и ИИН.
```
```
Здравствуйте! Прошу обновить данные по ИИН — у меня новый паспорт. Вот нотариальный перевод.
```
```
Здравствуйте! Прошу зарегистрировать мой номер в Базе мобильных граждан (БМГ) на мой ИИН.
```
- Find ЦОН branches on 2GIS. Mornings have queues; a Russian‑speaking companion helps.

## Agent toolkit
- Browser control (Claude in Chrome extension or the desktop app's built‑in browser) to walk through egov and read errors; else screenshots.
- File access to locate the .p12 and documents; never upload the .p12 anywhere.
- Notes/checklist for key expiry and status.

## When stuck — escalation
1. eGov/ЭЦП technical problem → 1414 (voice; give a Russian script). Astana Hub cannot fix eGov.
2. ЭЦП issuance → back to ЦОН or pki.gov.kz support.
3. Other foreigners: Astana Hub Digital Nomad participants' Telegram channel (comment threads), Almaty/Astana expat chats.
4. On the Digital Nomad route: Astana Hub 1818 / info@astanahub.com (all channels in `kz-vnzh-dnr-roadmap`).