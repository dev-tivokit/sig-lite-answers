# SIG Lite Answer Kit

25 sample SIG Lite-style vendor security questionnaire answers, with a CSV for import into your answer library. Free, MIT licensed.

SIG Lite is the condensed Standardized Information Gathering questionnaire that enterprise procurement teams send to lower-risk vendors. Depending on the edition it runs roughly 120 to 200 questions. The 25 answers here cover the domains that repeat most often: access control, encryption, logging, vulnerability management, change management, incident response, backups, subprocessors, HR and physical security, data deletion, AI data use, SOC 2 status, and cyber insurance.

## What is in this repo

- `answers.csv` — 25 answers with columns `id, domain, question, answer`
- `README.md` — this file: scope, adaptation notes, and lint status

## Lint status

`node sq-lint/sq-lint.mjs answers.csv` reports **25 answers, 0 errors, 19 style warnings**. The warnings are left visible on purpose: 14 rows need your own numeric frequency or retention figure (`R011`), 3 rows mention encryption without naming the cipher or key custodian (`R008`), and 2 rows use absolute wording (`R006`) that a reviewer will ask you to prove.

## How to adapt these answers

1. Replace every provider, region, date, and quarter with your actual facts before sending.
2. Delete any control you have not implemented and state the gap with a dated remediation plan. Security reviewers score an honest gap with a plan higher than a vague yes.
3. Attach the evidence artifact each answer names: policy section, export, report, or the system that produces the log.
4. Add a last-reviewed date to each row so the next questionnaire does not restart from zero.
5. Confirm the SIG Lite edition your buyer sent before submission; SIG Lite is a licensed instrument from Shared Assessments.

## Why these answers are written this way

Each answer follows four parts: answer the question directly, state the control in concrete terms, give a number or timeframe, and name the evidence. Compare:

- Weak: "We take security seriously and use industry-leading encryption."
- Strong: "Yes. Customer data is encrypted at rest with AES-256, and keys are managed in a dedicated KMS with annual rotation. All external traffic uses TLS 1.2 or higher. Evidence to attach: KMS key policy export, TLS configuration snippet, and an SSL Labs scan report."

## Full 80-answer library

If you would rather start from a finished library than draft from scratch, TivoKit publishes an 80-answer Vendor Security Questionnaire Answer Library mapped to SIG Lite, CAIQ, SOC 2, and ISO 27001 with evidence columns and pre-certification wording. It is a one-time $9 download with a 14-day refund, and sample rows are visible on the product page before purchase.

- Guide with all 25 answers: https://www.tivokit.com/guides/sig-lite-answers
- 80-answer library ($9 one-time): https://www.tivokit.com/packs/vendor-security-answer-library
- Security questionnaire responder tool: https://www.tivokit.com/tools/security-questionnaire-responder
- Merged 37-answer hub (SIG Lite + CORE): https://github.com/dev-tivokit/security-questionnaire-answers
- Answer linting CLI: https://github.com/dev-tivokit/sq-lint
- 12-answer starter CSV: https://github.com/dev-tivokit/sq-answer-starter

These samples are general drafting aids, not legal or compliance advice.

## License

MIT. See LICENSE.
