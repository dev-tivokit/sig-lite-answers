# SIG Lite Answer Kit

25 sample SIG Lite-style vendor security questionnaire answers, with a CSV for import into your answer library. Free, MIT licensed.

SIG Lite is the condensed Standardized Information Gathering questionnaire that enterprise procurement teams send to lower-risk vendors. Depending on the edition it runs roughly 120 to 200 questions. The 25 answers here cover the domains that repeat most often: access control, encryption, logging, vulnerability management, change management, incident response, backups, subprocessors, HR and physical security, data deletion, AI data use, SOC 2 status, and cyber insurance.

## What is in this repo

- `answers.csv` — 25 answers with columns `id, domain, question, answer`
- `README.md` — the same answers in readable form plus adaptation notes

## How to adapt these answers

1. Replace every bracketed value (provider, region, date, quarter) with your actual facts before sending.
2. Delete any control you have not implemented and state the gap with a dated remediation plan. Security reviewers score an honest gap with a plan higher than a vague yes.
3. Attach an evidence pointer to each answer: policy name, report section, or the system that produces the log.
4. Add a last-reviewed date to each row so the next questionnaire does not restart from zero.
5. Confirm the SIG Lite edition your buyer sent before submission; SIG Lite is a licensed instrument from Shared Assessments.

## Why these answers are written this way

Each answer follows four parts: answer the question directly, state the control in concrete terms, give a number or timeframe, and name the evidence. Compare:

- Weak: "We take security seriously and use industry-leading encryption."
- Strong: "Yes. Customer data is encrypted at rest with AES-256, and keys are managed in a dedicated KMS with annual rotation. All external traffic uses TLS 1.2 or higher."

## Full 80-answer library

If you would rather start from a finished library than draft from scratch, TivoKit publishes an 80-answer Vendor Security Questionnaire Answer Library mapped to SIG Lite, CAIQ, SOC 2, and ISO 27001 with evidence columns and pre-certification wording. It is a one-time $9 download with a 14-day refund, and sample rows are visible on the product page before purchase.

- Guide with all 25 answers: https://www.tivokit.com/guides/sig-lite-answers
- 80-answer library ($9 one-time): https://www.tivokit.com/packs/vendor-security-answer-library
- Security questionnaire responder tool: https://www.tivokit.com/tools/security-questionnaire-responder
- Answer linting CLI: https://github.com/dev-tivokit/sq-lint
- 12-answer starter CSV: https://github.com/dev-tivokit/sq-answer-starter

These samples are general drafting aids, not legal or compliance advice.

## License

MIT. See LICENSE.
