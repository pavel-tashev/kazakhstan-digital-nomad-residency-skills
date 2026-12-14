# Kazakhstan Digital Nomad Residency — AI agent skills

[![Version](https://img.shields.io/github/v/release/pavel-tashev/kazakhstan-digital-nomad-residency-skills?label=version)](https://github.com/pavel-tashev/kazakhstan-digital-nomad-residency-skills/releases/latest)

> [!WARNING]
> **No guarantee.** The procedures change frequently, so we do not guarantee that the information here is still valid. To the best of our knowledge, it is valid as of **14 December 2026**; anything may have changed since. Always check the latest Astana Hub announcements and official sources before you act.

Open, free skills and a knowledge base that let an AI agent (Claude or any other LLM agent) guide a foreigner step by step to a **Kazakhstan residence permit (ВНЖ / ПМЖ)** through the **Astana Hub Digital Nomad Residency** programme.

> **Unofficial, community‑made.** Not affiliated with Astana Hub, the Ministry of Internal Affairs or any government body.
> **Version 2.1.1** · covers the **ЦОН procedure announced on 14 December 2026** (from Astana Hub's guide, not yet tested by applicants); other facts verified in Almaty, October–December 2026.

## Which version do I need?

**The application process changed on 14 December 2026.**

| When you apply | Process | Version |
|---|---|---|
| Before 14 December 2026 | Online on eGov, then originals to the migration service | [1.0.0](https://github.com/pavel-tashev/kazakhstan-digital-nomad-residency-skills/releases/tag/v1.0.0) |
| From 14 December 2026 | In person at the ЦОН (Public Service Centre) | [2.x, latest](https://github.com/pavel-tashev/kazakhstan-digital-nomad-residency-skills/releases/latest) |

Version 1 is a snapshot and is no longer updated. If you already applied on eGov, the current version still covers your case: see [`kz-egov-p4109-application`](skills/kz-egov-p4109-application/SKILL.md) and «Old route» in [`kz-vnzh-dnr-roadmap`](skills/kz-vnzh-dnr-roadmap/SKILL.md).

## Before you start

You need both of these before applying at the ЦОН:
1. **An ИИН** (individual identification number) — free, 1 working day, in the QazETA app or at a ЦОН.
2. **A registered address in Kazakhstan** — the owner of your flat registers your stay there.

How to get them: [`kz-ecp-and-egov-access`](skills/kz-ecp-and-egov-access/SKILL.md).

## Open questions about the new process

Not answered yet, as of 14 December 2026. If you know an answer, please [open an issue](https://github.com/pavel-tashev/kazakhstan-digital-nomad-residency-skills/issues) with the source.

1. **Earlier eGov applications:** are they and the fees already paid still valid, or must people apply again?
2. **End of the programme:** the pilot runs until 31 December 2026. Is it extended?
3. **Fingerprint certificate:** where do you get it before the ЦОН visit?
4. **Owner's consent:** does the ЦОН return the original, or are two needed? It is required again for the plastic card.
5. **Consent wording:** is the official phrase «На постановку на постоянный регистрационный учёт» enough on its own?
6. **Police body line:** what should be written in «наименование органа полиции» at the top of the form?
7. **Proof for visa B8:** the ЦОН must give a receipt (расписка) for the documents ([order in force since 11 December 2026](https://www.zakon.kz/pravo/6540613-izmenilis-pravila-vydachi-inostrantsam-rvp-i-pmzh.html)). Do the migration police accept it for visa B8?

## What's inside

| Skill | Use it for |
|---|---|
| [`kz-vnzh-dnr-roadmap`](skills/kz-vnzh-dnr-roadmap/SKILL.md) | Main guide: stages, deadlines, costs, escalation contacts, agent toolkit. Start here |
| [`kz-dnr-astana-hub-application`](skills/kz-dnr-astana-hub-application/SKILL.md) | Stage 1: eligibility, CV, motivation letter, portfolio, AI interview, getting the ходатайство |
| [`kz-ecp-and-egov-access`](skills/kz-ecp-and-egov-access/SKILL.md) | **Start here if you have no ИИН or registered address.** Also personal ЭЦП (digital signature), phone in БМГ, NCALayer troubleshooting |
| [`kz-con-rpp-application`](skills/kz-con-rpp-application/SKILL.md) | Stage 2 since 14 Dec 2026: applying in person at the ЦОН — folder, Word form, fee, visit, card |
| [`kz-egov-p4109-application`](skills/kz-egov-p4109-application/SKILL.md) | Old online route on egov.kz (P41.09), for people who filed before 14 Dec 2026 |
| [`kz-vnzh-documents`](skills/kz-vnzh-documents/SKILL.md) | Paper folder for the ЦОН: criminal record, 028/у, notary, landlord consent and arrival notification, fingerprinting |
| [`kz-b8-stay-visa`](skills/kz-b8-stay-visa/SKILL.md) | Staying legal while waiting: visa B8 forms, fee, scripts, fallback |

Plus:
- [`docs/`](docs) — process overview, checklist, FAQ, differences by citizenship and district, log of rule changes.
- [`templates/`](templates) — ready texts: landlord message, window scripts, fee requisites block, заявления, messages to Astana Hub.

## The process at a glance

```
ИИН + registered address in Kazakhstan
        │
        ▼
Astana Hub application ─► AI interview ─► commission ─► ходатайство (valid 6 months)
        │
        ▼
Paper folder + fingerprint certificate + fee 17 300 ₸ + Word form (printed unsigned + USB)
        │
        ▼
In person at the ЦОН of your registered district ─► wait from 45 days ─► (visa B8 if your stay ends)
        │
        ▼
SMS ─► РПП at the ЦОН ─► plastic residence card at the ЦОН
```

Details: [docs/process-overview.md](docs/process-overview.md).

## How to use

### Claude (claude.ai / desktop app)
1. Download this repository as ZIP (Code → Download ZIP) and unzip.
2. For each folder in `skills/`, zip the folder and upload it as a skill in Claude's settings (Skills section), or paste a `SKILL.md` into a chat and ask Claude to save it as a skill.
3. Start a chat: *"Help me get a residence permit in Kazakhstan via Digital Nomad Residency."*

### Claude Code
```bash
git clone https://github.com/pavel-tashev/kazakhstan-digital-nomad-residency-skills
cp -r kazakhstan-digital-nomad-residency-skills/skills/* ~/.claude/skills/
```

### Other agents / LLMs
Each `SKILL.md` is plain Markdown with a short YAML header (`name`, `description`). Load `kz-vnzh-dnr-roadmap` as system context and the others on demand when the description matches the task.

### What the agent needs to work well
- **Browser control** (e.g. Claude in Chrome) — to walk through astanahub.com and egov.kz together with you. You log in and type passwords yourself; the agent never pays or signs for you.
- **Access to your documents** (a folder or attachments) — to read papers and fill forms.
- **Document tools** — DOCX/PDF creation and filling.
- Optional: email connector (drafts to Astana Hub), calendar/reminders (deadlines). Telegram has no connector — the agent drafts, you post.
- **The programme's Telegram channel [«Digital Nomad»](https://t.me/+NoVcgIkBWodhYWMy)** — rules are announced there first. [More about the channel and the participants' chat](skills/kz-vnzh-dnr-roadmap/SKILL.md#telegram-where-rules-are-announced-first).

## Key facts (2026)

| Item | Value |
|---|---|
| Petition validity | 6 months from issue |
| State fee | 17 300 ₸ (4 МРП), КБК 108126, КНП 911 |
| Waiting time after submission | from 45 calendar days |
| Visa B8 (single entry, ≤90 days) | 30 275 ₸ (7 МРП) |
| Residence card | 0.2 МРП (865 ₸) |
| Typical total cost | ~100 000 ₸ |
| Do not | leave Kazakhstan before the decision; overstay your visa |

## Contributors

- [@pavel-tashev](https://github.com/pavel-tashev) — author, from the EU
- [@zernie](https://github.com/zernie) — practice guide, from Russia

## Contributing

Rules change. If something here is outdated or you went through a stage differently (another city, district or citizenship), open an issue or pull request — see [CONTRIBUTING.md](CONTRIBUTING.md). Please **never** commit personal documents or personal data.

## License

[CC BY 4.0](LICENSE) — free to use, share and adapt with attribution.

---

### Кратко по‑русски
Бесплатный неофициальный набор инструкций для AI‑агентов, который пошагово помогает иностранцам получить ВНЖ Казахстана по программе Digital Nomad Residency (Astana Hub): заявка, ИИН и ЭЦП, подача документов и анкеты в ЦОН, виза B8. Правила часто меняются — сверяйтесь с последними объявлениями Astana Hub.
