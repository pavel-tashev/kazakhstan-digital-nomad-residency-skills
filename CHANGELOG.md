# Changelog

## [2.1.1] — 2026-12-14
Corrections to the application form rules in `kz-con-rpp-application` and the checklist, from additional recommendations posted in the «Digital Nomad» channel:
- Relatives: the full date of birth is required. Earlier versions said the year, which is not enough.
- Study and work: the address is where the applicant lived at that time, not the address of the employer or school.
- Full official names of employers and schools; a job title for every job.
- Name never changed: write «Не менял(а)».

If you filled in the form with an earlier version, check fields 2, 11 and 13 before the visit.

## [2.1.0] — 2026-12-14
- README: a warning that the information is not guaranteed and is valid as of 14 December 2026.
- ИИН and registered address are now the required first step, with instructions: QazETA app, ЦОН, arrival notification by the flat owner.
- Non‑Russian criminal records: apostille and notarized Russian translation are required.
- README: open questions about the new process.
- ЦОН receipt and 15 working days to fix papers (Interior Ministry order № 892, in force since 11 December 2026).
- README: which version to use before and after 14 December 2026.
- `kz-con-rpp-application` checked against the blank form «анкета ВНЖ.docx»: the criminal record sentence is not printed in the form, so its text is now given; added the police body line, the two signature places and the officer's part.

### Not yet verified
- The ЦОН procedure and the QazETA route: no reports from our contributors yet.
- The open questions listed in the README.

## [2.0.0] — 2026-12-14
New application procedure: since 14 December 2026 documents are handed in personally at the ЦОН instead of through eGov.
- New skill `kz-con-rpp-application`: document package, Word form field by field, state fee, visit to the ЦОН, SMS, plastic card, open questions.
- `kz-egov-p4109-application` is now the old route, kept for people who filed on eGov earlier.
- Updated rules: owner's consent without an end date, passport data page only, fingerprint certificate before the visit, fee at a Halyk terminal, copy of the РВП if there is one.
- Updated roadmap, documents, checklist, FAQ, process overview, landlord message and window phrases.
- Telegram: how to join the «Digital Nomad» channel and the participants' chat.
- More details from the Astana Hub guides, and a version badge in the README.

### Not yet verified
- The ЦОН procedure is based on Astana Hub's guide, form instructions and channel posts; no applicant reports yet.
- The blank form itself was not checked against the field list.
- What happens to applications and fees already filed on eGov.

## [1.0.0] — 2026-12-14
First public version.
- 6 skills: roadmap, Astana Hub application, ИИН/ЭЦП/eGov access, eGov P41.09 application, document folder, visa B8.
- Docs: process overview, checklist, FAQ, log of rule changes.
- Templates: landlord message, window scripts, B8 fee block, B8 заявление, п. 19 fallback заявление, messages to Astana Hub.
- Verified in Almaty, Oct–Dec 2026.
- Practice for applicants from Russia by [@zernie](https://github.com/zernie): Astana Hub form fields and the 23 professions, CV/letter/portfolio rules, AI interview, criminal record for Russians, housing papers by district, eGov form traps, pre‑approval practice, residence card and keeping the ВНЖ.
- Docs: differences by citizenship and district.

### Not yet verified
- Visa B8 pickup and extension.
- Decision → РПП → residence card at ЦОН.
