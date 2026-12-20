# PhysioBase

Self-hosted knowledge base, clinical documentation and practice management tool
for physiotherapy and other therapeutic professions: one static Go binary, one
SQLite file, patient data stays on your own server.

- **Source code:** https://github.com/dobo290/physiobase (mirror: https://gitlab.com/dobo290/physiobase)
- **Live demo:** https://physiobase.gpl-nas.de (admin / demo1234)
- **Feedback:** https://feedback.gpl-nas.de/feedback
- **Version in the repository:** 0.31.2 · Roadmap stand: 20.12.2026

## Pages

- [Usage & Features (User Manual EN)](Usage-and-Features) – complete day-to-day
  reference guide: interface, keyboard shortcuts, roles & per-patient access,
  patient records, assessments & body chart, prescriptions & billing, calendar,
  handouts, summaries, knowledge base, account & administration (generated from
  `docs/user-guide.md`).
- [Bedienung & Features (Handbuch DE)](Bedienung-und-Features) – vollständiges
  deutsches Nachschlagewerk für den Praxisalltag (generiert aus
  `docs/bedienung.md`).
- [Features (Concise overview EN)](Features) – compact English overview of all
  implemented features (generated from `docs/features.md`).
- [Roadmap](Roadmap) – what is planned and what is done. The source of truth is
  `ROADMAP.md` in the repository; this page is generated from it by
  `scripts/wiki-sync.sh`.
- [Versioning and release process](Versioning) – how version numbers are assigned
  and how a release reaches the forge, GitHub, GitLab and the running instances.
- [Compliance roadmap](Compliance) – data protection and medical requirements: what
  is covered, what is missing, and the legal basis per item.
- [Hosting](Hosting) – server sizing, network, backup, hardening, and what an IT
  provider needs to know to run an instance for a practice.

## Principles

- One static Go binary, one SQLite file, no cloud dependency.
- Pages are rendered on the server; JavaScript only where it adds real value.
- Data stays where it belongs: on your own server. Official reference data
  (ICD-10-GM, ICF, remedy catalogue, prices) is imported from official sources and
  kept locally, so no feature needs an internet connection at runtime.
- German user interface today, built so that other languages can be added.
