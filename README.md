# The 3DS Oracle

> **Public disclosure record and standards proposal.** This repository explains
> a confidentiality problem in some browser-mediated EMV 3-D Secure (3DS) flows:
> account-linked differences can become visible too early, before the system has
> strong proof that the caller is entitled to query that specific account. It
> contains no attack tooling, no real card data, no raw network captures, and no
> reusable operational material.

- **Research monograph:** [arXiv:2610.32206](https://arxiv.org/abs/2610.32206)
- **Short formal disclosure:** [PUBLIC_DISCLOSURE.md](PUBLIC_DISCLOSURE.md)
- **Claims and evidentiary limits:** [CLAIMS.md](CLAIMS.md)
- **Corrections:** [CORRECTIONS.md](CORRECTIONS.md)

## Plain-English Summary

When a customer pays online, the merchant may run **EMV 3-D Secure (3DS)**
before any payment authorization is sent for clearing. In plain terms, 3DS is
the extra security step that helps decide whether a purchase can continue in the
background or whether the cardholder must complete additional verification.

In the flows studied here, that decision path can begin doing informative,
account-linked work before the caller has strongly proved authority over the
account being queried. If a browser-facing integration then reflects those
differences back to the caller, the system is doing more than authentication. It
is also giving the caller a way to sort or screen payment-account inputs.

This repository argues that the core issue is not only one gateway bug or one
merchant mistake. It is a broader ordering problem across a multi-party payment
stack: account-linked processing can happen too early, and some integrations can
make the results visible at the edge.

## Why This Matters

- **For issuers:** early screening signals can help attackers sort promising
  accounts before downstream fraud controls engage.
- **For merchants and gateways:** the risk may sit upstream of payment
  authorization and outside the checkout team's usual fraud dashboard.
- **For regulators and public-interest bodies:** this is not only a fraud issue.
  It is also a confidentiality, accountability, and governance issue.
- **For the broader public:** a system presented as security can, under some
  conditions, become useful for reconnaissance instead.

## The Basic Flow

Under EMV 3DS, messages typically move through the following path before
financial authorization:

```text
Buyer / Caller  -->  Merchant & 3DS Server  -->  Card Scheme DS  -->  Issuing Bank (ACS)
  (browser/API)       (checkout integration)      (range routing)      (account handling)
```

That ordering matters. The card number is evaluated during the 3DS stage before
payment clearing, and some important decisions can happen before any visible
cardholder challenge is completed.

## The Core Claim

The repository makes a narrow but important claim:

- In some browser-mediated 3DS deployments, pre-authorization processing can
  produce caller-visible differences tied to the submitted account context.
- Those differences can appear before payment authorization and before strong
  cardholder proof.
- That is enough to create a low-visibility screening surface, even without
  proving full credential validity or downstream payment success.

This is not a claim that every 3DS deployment is exploitable. It is not a claim
that every observed difference proves a live, chargeable account. The evidence
supports a more bounded conclusion: in the tested path, the system exposed
repeatable account-linked differences too early.

Said more simply: protocol-peer authentication is not the same thing as
authority over the exact account query being made.

## What The Study Found

The primary controlled study examined **one** browser-channel integration:
PayPal Braintree and CardinalCommerce on a researcher-controlled checkout.

- **Seven Visa and Mastercard cohorts** were studied.
- **Seven researcher-owned issued cards** were paired with adjacent same-range
  Luhn-valid comparison inputs.
- **Five fresh off-context sessions** were run for each input.
- **140 lookup observations** were recorded.
- **Zero payment authorizations** were submitted.

The observed pattern was:

- **Six of seven cohorts** separated at the first lookup reply.
- **One additional cohort** returned a uniform challenge-required result at
  lookup but separated when the initial challenge request was posted without any
  OTP submission.
- **Some challenge-free responses** exposed pre-authorization artifacts such as
  `CAVV`, `ECI`, and related authentication metadata to the caller before
  clearing.

The full evidence record is in [EVIDENCE.md](EVIDENCE.md), and the formal claim
boundaries are in [CLAIMS.md](CLAIMS.md).

## What The Study Does Not Claim

This repository is intentionally conservative about scope.

- It does **not** claim universal exposure across all EMV 3DS deployments.
- It does **not** claim that every compared input corresponded to a live issued
  account.
- It does **not** claim that the observed pre-authorization differences prove
  full credential validity or payment usability.
- It does **not** attribute every observed branch to a specific internal actor
  without backend logs.
- It does **not** publish reproduction instructions, raw captures, or dual-use
  operational material.

## Why Existing Defenses Leave Gaps

Several familiar defenses help, but they do not fully repair the problem if the
system still performs informative account-linked work before proof.

- **Downstream fraud systems see payment attempts, not always pre-proof 3DS
  lookups.** A probe that stops before authorization may avoid the usual
  clearing-layer controls.
- **IP throttling alone is fragile.** Public third-party archives already show
  automation built around proxy rotation and distributed traffic.
- **Client-visible defensive signals can become feedback.** If the caller sees
  distinct reason codes or blocking patterns, those responses can help calibrate
  the next probe.
- **Superficial normalization can relocate the leak.** If one early difference
  is hidden but the same distinction reappears in challenge initiation, payload
  shape, or timing, the confidentiality problem remains.

## Why This Is Bigger Than One Integration

This repository treats the issue as a multi-party architectural problem rather
than as one isolated implementation defect.

- The **merchant or gateway** controls the public-facing integration edge.
- The **Directory Server** performs range and routing functions.
- The **issuer-side ACS** makes authentication-related decisions.
- The **specification stack** leaves important admission and projection behavior
  to deployment choices.

That split matters for disclosure and accountability. Each component can appear
locally reasonable while the overall system still reveals too much too early.

## Public Operational Context

This repository also reviews public, third-party evidence showing that
authentication-stage classification is not only a laboratory concern.

- Public archives show scripts and services that classify 3DS outcomes at the
  lookup stage.
- Practitioner reporting has described high-volume abuse of 3DS rails for
  reconnaissance and filtering.
- Mastercard's patent application
  [`US 2026/0134429 A1`](SOURCE_CROSSWALK.md) recognizes "authentication BIN
  attack" behavior and proposes reactive scoring and signaling.

Those materials do not prove prevalence in every environment. They do show that
the underlying attacker value is recognized outside this study.

## What Better Design Looks Like

The fix is not only "hide one code" or "block one script." The deeper design
goal is:

- **Do not perform informative account-linked work before justified proof for
  that exact query.**
- **Do not reflect internal diagnostic detail back to browser-facing callers.**
- **Do not let early defensive signals become attacker-visible feedback.**
- **Do require uniform, constant-time behavior when authority is absent.**

This repository therefore separates:

- **Immediate containment:** remove client-visible reason codes and internal
  artifacts, bind checkout context server-side, make transitions single-use, and
  keep anomaly detection backend-only.
- **Architectural repair:** require independently verified authority before
  account-linked routing or issuer-side evaluation, or return one uniform
  terminal response when such authority is absent.

See [MITIGATIONS.md](MITIGATIONS.md) and
[CONSORTIUM_REFORM.md](CONSORTIUM_REFORM.md).

## Repository Guide

| Document | Purpose |
|---|---|
| [PUBLIC_DISCLOSURE.md](PUBLIC_DISCLOSURE.md) | Short formal disclosure statement |
| [CLAIMS.md](CLAIMS.md) | Claim ledger separating proof, bounded observation, and proposal |
| [EVIDENCE.md](EVIDENCE.md) | Evidence ledger and public-source review |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Threat model, channel model, and CWE mapping |
| [SOURCE_CROSSWALK.md](SOURCE_CROSSWALK.md) | Source limits, specification mapping, and patent reference handling |
| [MITIGATIONS.md](MITIGATIONS.md) | Practical mitigation guidance |
| [CONSORTIUM_REFORM.md](CONSORTIUM_REFORM.md) | Standards-level reform proposal |
| [CONFORMANCE_FRAMEWORK.md](CONFORMANCE_FRAMEWORK.md) | Verification framework for testing candidate fixes |
| [ACTION_REQUEST.md](ACTION_REQUEST.md) | Requested next steps from ecosystem actors |
| [SELF_ASSESSMENT.md](SELF_ASSESSMENT.md) | Safe review procedure for authorized operators |
| [TIMELINE.md](TIMELINE.md) | Researcher-reported coordination and disclosure chronology |
| [CORRECTIONS.md](CORRECTIONS.md) | Public correction log |
| [SCOPE_AND_ETHICS.md](SCOPE_AND_ETHICS.md) | Harm minimization and dual-use boundaries |
| [AI_ASSISTANCE.md](AI_ASSISTANCE.md) | Editorial AI disclosure |

## Coordinated Disclosure

All disclosure and coordination entries are researcher-reported and preserved in
[TIMELINE.md](TIMELINE.md), including contacts with:

- `CISA VINCE-NT` / CISA CVD
- `CERT/CC`
- `EMVCo`
- `MITRE CVE Program`
- Vendor and scheme security channels including PayPal, Visa, Mastercard, and
  American Express

The multi-party character of the issue matters here too: some coordinators
treated the problem as specification-level and cross-organizational rather than
as a standard single-vendor software defect.

## Safety, Ethics, and Citation

This repository contains no PAN or BIN fragments, no real card data, no tokens,
no raw captures, and no reusable attack material. It is intended as a public
record, evidence index, and reform proposal.

Corrections and technical feedback are welcome through GitHub issues citing the
relevant claim or correction entry.

- **Research study citation:** `arXiv:2610.32206`
- **Disclosure and standards proposal citation:** [CITATION.cff](CITATION.cff)

## License

Unless a file states otherwise, the original repository materials are licensed
under `CC BY-NC-ND 4.0`. That permits non-commercial redistribution with
attribution, but does not permit distributing modified versions or commercial
reuse without prior written permission. See [LICENSE.md](LICENSE.md).
