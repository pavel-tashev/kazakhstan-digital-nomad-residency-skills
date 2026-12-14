---
name: "kz-ecp-and-egov-access"
description: "Help a foreigner in Kazakhstan get an ИИН (QazETA app or ЦОН) and a registered address, a personal ЭЦП digital signature, a phone in the БМГ, and working egov.kz login with NCALayer — including troubleshooting."
---

# ИИН, registered address, ЭЦП and eGov access for foreigners (Kazakhstan)

Used on its own by any foreigner who needs state e‑services, and as a step of the ВНЖ route (`kz-vnzh-dnr-roadmap`). Facts from Almaty, 2026; re‑check on egov.kz and pki.gov.kz before a visit.

> Since 14 Dec 2026 the ВНЖ application goes through the ЦОН on paper, and its guide asks for the ИИН but not for an ЭЦП or eGov login. Get the ИИН, the registered address and the phone first; the ЭЦП is still useful for other e‑services and for checking an old eGov request.

## Goal state
1. Active ИИН with up‑to‑date passport data — required.
2. Registered address in Kazakhstan — required.
3. KZ mobile number registered to that ИИН in the БМГ (mobile citizens base).
4. Personal ЭЦП (.p12, GOST) with a known password, backed up.
5. NCALayer installed; egov.kz login with ЭЦП works.
Check what the person already has before sending them anywhere.

## ИИН — how to get it
The ИИН (individual identification number, IIN) is the first thing to get: without it there is no ВНЖ application at the ЦОН, bank account or ЭЦП. It is free and takes 1 working day, not counting the day of application. The person must be in Kazakhstan legally: the border crossing is checked, and since 6 Dec 2026 also the legality of the stay.

**Way 1 — QazETA mobile app** (pilot, 9 Nov 2026 – 9 Nov 2027; works for a new ИИН and for corrections)
1. Install QazETA from the official app store, register, give consent to data processing.
2. Photograph the passport and pass the biometric check.
3. Choose the service for creating or correcting an ИИН.
4. Confirm the phone's location and pass the liveness check.
5. Check the data filled in automatically; add place of birth, contacts and nationality.
6. Submit. Follow the status in the app and download the registration certificate as a PDF.

**Way 2 — in person at a ЦОН**
1. Take the valid passport, and its notarized Russian translation if it is in Latin script. The official page asks for a translation only if the name is in neither Cyrillic nor Latin, but the rules mention a notarized translation with the application, and ЦОН staff usually want it.
2. Fill in the application at the ЦОН. Names are taken from the machine‑readable zone of the passport.
3. If something is wrong or missing, there are 2 hours to fix it, otherwise the application is refused. Check the papers before going.
4. Take the receipt, then collect the registration certificate (Регистрационное свидетельство).
```
Здравствуйте! Я иностранец, временно нахожусь в Казахстане. Прошу оформить мне ИИН. Вот паспорт и нотариальный перевод.
```

**After that**
- Keep the certificate: its number, date, place and issuer go into field 1 of the ВНЖ form.
- New passport or changed data → correct the ИИН record first, in the app or at a ЦОН, with the proof of the change.
- One notarized passport translation can serve the ИИН, the ЦОН folder and visa B8: let it cover the photo page and the current KZ visa page.
- After an update, wait ~1 working day before applying for the ЭЦП; same‑day may be refused.

Sources (Dec 2026): [gov.kz service page](https://www.gov.kz/services/3991?lang=ru) · [QazETA pilot](https://digitalbusiness.kz/2026-11-10/inostrantsi-mogut-poluchit-iin-v-kazahstane-onlayn-za-odin-den-kak-eto-sdelat/) · [rules since 6 Dec 2026](https://www.zakon.kz/pravo/6540020-oformlenie-iin-inostrantsam-vneseny-izmeneniya-v-pravila.html). The app route has not been tested by our contributors.

## Registered address
The ИИН and the address are two separate things, and both are needed before the ВНЖ application. The address decides which ЦОН takes the documents.
- Who does it: the host (the owner of the flat), not the foreigner. They must report the arrival within 3 working days, and again after a change of address.
- How: online with the owner's ЭЦП at vmp.gov.kz or egov.kz, in the eQonaq app, or on paper at the district migration service.
- The address must be the real one. Use the flat whose owner will also sign the notarized consent, so that the notification, consent, form and ЦОН district all match.
- Ask the owner for a PDF or screenshot, and check that it is still valid on the day of the ЦОН visit. Details: `kz-vnzh-documents`.
- Permanent registration (прописка) comes later, after the РПП.
```
Здравствуйте! Прошу оформить уведомление о моём прибытии по адресу квартиры (vmp.gov.kz, egov.kz или приложение eQonaq) и прислать мне подтверждение. Срок — 3 рабочих дня.
```
Source: [gov.kz, registration of foreigners](https://www.gov.kz/org/mfa/press/article/details/6717?lang=ru).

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