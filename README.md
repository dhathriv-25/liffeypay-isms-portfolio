# LiffeyPay ISMS – ISO 27001 Portfolio Project

> LiffeyPay Ltd is a **fictional** company created for this portfolio. Any resemblance to a real company is coincidental.

## About the project
[2–3 sentences: what LiffeyPay is (Dublin e-money fintech, ~120 staff, AWS), and that you are building its ISO/IEC 27001:2022 ISMS with DORA and GDPR in mind.]

## What's inside
| Folder | Contents | Standard reference |
|---|---|---|
| 01-context-and-scope | Company profile, context, interested parties, scope, classification scheme, data-flow diagram | ISO 27001 cl. 4; Annex A 5.12–5.13 |
| 02-assets | Asset register (25 assets) | Annex A 5.9 |
| 03-risk-assessment | Risk methodology and risk register (25 risks) | ISO 27001 cl. 6.1.2; ISO 27005 |

## Key findings so far
- ** Several High risks – MFA fatigue on Entra ID,
  database admin accounts without MFA, an AWS root account without hardware MFA and
  long-lived GitHub tokens – come down to weak authentication. One control
  (phishing-resistant MFA with just-in-time admin access) would reduce several risks at once.
- ** Critical services depend on CardCore, Harbour Bank,
  VerifyID, SecMonitor and AWS, but existing controls rely mainly on contract clauses rather
  than ongoing review of supplier security evidence – a gap DORA specifically targets.
- ** Laptop theft dropped from High to Low after controls,
  because full-disk encryption reduces the *impact* of a stolen device, not just the likelihood.

## What I learned
- **A risk needs all four parts:** threat, vulnerability, asset and impact. The vulnerability
  must be a weakness that can be fixed (e.g. "no MFA on admin accounts"), not an event
  (e.g. "credentials stolen").
- **Most controls reduce likelihood, not impact** – encryption is a notable exception – and
  residual risk can never exceed inherent risk.
- **Accountability can't be outsourced.** A supplier can run a service, but the risk owner
  is always a LiffeyPay role – a core DORA principle.

## Status
- [**x**] Day 1 – Context, scope, assets, data flows
- [**x**] Day 2 – Risk methodology and risk register
- [ ] Day 3 – Risk treatment and Statement of Applicability
- [ ] Day 4 – Policy pack
- [ ] Day 5 – DORA third-party risk
- [ ] Day 6 – Internal audit and management review
