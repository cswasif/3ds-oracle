# Source crosswalk

This crosswalk records what each source supports and, equally importantly, what
it does not support. It is a source map, not a substitute for the normative
source documents.

For broader readers, this file is the citation-control layer for the repository.
It prevents the public record from claiming more than the sources can actually
bear.

| Source | Pinpoint | Supports | Does not support |
|---|---|---|---|
| EMV 3-D Secure Protocol and Core Functions Specification v2.3.1.1 | Browser flow Req. 80 | Range-specific protocol-version lists and, when present, 3DS Method URL retrieval from prior PRes data. | A fresh DS query per transaction, arbitrary-caller access, or public account-status disclosure. |
| Same | Req. 89 | 3DS Server DS selection using BIN and optionally other Cardholder Account Information. | A requirement to expose selected routing to an upstream caller. |
| Same | Reqs. 97 and 98 | DS participating-range and ACS-capability checks before forwarding to an ACS. | That a failed check proves account nonexistence or becomes browser-visible. |
| Same | Req. 104 | ACS generates `acsTransID` when processing an AReq. | That `acsTransID != dsTransID` alone confirms an active cardholder record or internal ACS ledger query without correlated traces. |
| Same | Req. 105 | ACS uses Cardholder Account Number to determine whether authentication is available or can be completed; sets TS/Reason as defined by specific DS if unavailable. | A deterministic mapping from a particular account state to a public result. |
| Same | Reqs. 116 to 118 and Fig. 2.2 / Fig. 3.3 | 3DS Server passes "necessary information from the ARes message" to the 3DS Requestor Environment; dashed Requestor arrows are outside the Core protocol. | That the Core requires exposing raw ARes JSON or bypasses Requestor authentication controls. |
| Same | Reqs. 220 and 221; Step 18 | ACS sets a 30-second timeout for initial `CReq` and sends internal `RReq` (TS=N, Reason 14, Cancel 05) to DS, notifying Requestor; specifies no cardholder SMS/push alert on timeout. | Behavior of proprietary out-of-band push or independent bank notification systems. |
| Same | Req. 411 (Browser `02-BRW`) | If the Browser DS creates an ARes on the ACS's behalf (e.g., `transStatus = A`), it sets `acsTransID == dsTransID` and `acsReferenceNumber == dsReferenceNumber`. | That equal IDs alone identify the exact internal block policy (range vs. risk) without backend traces. |
| Same | Table A.1 (`acctNumber`, `cardExpiryDate`, `cardSecurityCode`, `transStatusReason`) | `acctNumber` (13 to 19 digits) is `AReq = R`; `cardExpiryDate` and `cardSecurityCode` are `AReq = C` (DS-specific); `transStatusReason` defines `01` to `30` (`05`, `08`, `13`, `14`, etc.) and reserves `80` to `99` for DS use. | That all 3DS deployments omit CVV validation or share identical DS reason-code semantics. |
| Same | Reqs. 447 to 451 | Requestor-initiated SPC can return status S, credential-list data, and SPC transaction data before the later holder assertion and second AReq. | That any particular deployment exposes this material to an untrusted party. |
| Same | Req. 210 and Annex A.12.3 | Unknown non-critical extensions are ignored and passed; unknown critical extensions are invalid, and critical extensions require EMVCo assignment. | That an optional extension prevents omission or legacy fallback. |
| EMV 3DS FAQ | Version-specific CRes and timeout guidance | Final-CRes and timeout interpretation used to scope the observation. | Behavior of the tested integration beyond captured observations. |
| US 2026/0134429 A1, *Systems and Methods for Use in Identifying Feature Data Consistent with Abnormal Network Traffic* | [0005], [0013] to [0015] | The disclosed threat model: estimated or guessed credentials and authentication responses used as signals. | Deployment, incidence, or effectiveness of the disclosed method. |
| Same | [0027] to [0035] | Feature data, snapshot data, transaction/BIN/merchant context, and trained-model examples. | That a specific deployed detector uses every example feature. |
| Same | [0036] to [0044]; claims 1 to 20 | Score/threshold decision, notification, AReq/ARes signaling, pausing, and blocking as disclosed responses to abnormal network traffic. | That a Reason-98-related client response proves this application or its model was used. |
| G+D Netcetera *Tech Tribe* Podcast | Episode S11E13, [*"Fraud Alert: Inside a Massive BIN Attack"*](https://youtu.be/IfHsmJHPOcs) | Practitioner incident confirmation of live botnets flooding 3DS rails (>10 tx/s) and abusing 3DS pre-authorization status codes for bank reconnaissance. | Formal mathematical proof of specification invariants across all untracked issuers. |
| OpenWay WAY4 ACS Advisory / [CVE-2021-35060](https://gist.github.com/exviry/9527ce2ccdc0718d3ffd1e3ca62cf304) | `/way4acs/enroll` endpoint | Historical precedent for pre-authorization card enumeration via observable response differences (CWE-209/CWE-203). | Architectural flaw across multi-party 3DS rails; isolated to single vendor software. |

## Citation policy

Use the patent's terms (specifically: **estimated or guessed credential**, **authentication
BIN attack**, **abnormal network traffic**, **feature data**, **snapshot data**,
**trained model**, **probability score**, **threshold**, **notify**, **pause**,
and **block**) only when describing the patent's disclosed threat and
detection architecture. Use EMV role names elsewhere.

All public claims should link to [CLAIMS.md](CLAIMS.md) and this crosswalk.

## Adyen/Saleor action-required mapping

| Source | Pinpoint | Supports | Does not support |
|---|---|---|---|
| [Saleor Adyen App overview](https://docs.saleor.io/developer/app-store/apps/adyen/overview) | Assumptions for transaction initialization/processing | The Adyen app can return `AUTHORIZATION_ACTION_REQUIRED` or `CHARGE_ACTION_REQUIRED` when an Adyen response contains an `action` for the storefront; the state can also occur when no `pspReference` is returned. | That every `AUTHORIZATION_ACTION_REQUIRED` is an Adyen `ChallengeShopper` result. |
| [Saleor payment-app guide](https://docs.saleor.io/developer/extending/apps/building-payment-app) | Follow-Up Actions | An action-required Saleor result asks the customer to complete 3DS, a redirect, mobile approval, or another provider step; Saleor passes provider action data to the storefront. | Which provider-specific result caused an archived action-required state. |
| [Adyen payment result codes](https://docs.adyen.com/online-payments/build-your-integration/payment-result-codes) | 3DS2 result codes | `ChallengeShopper` means issuer-required shopper authentication; `IdentifyShopper` means device fingerprinting; `RedirectShopper` means external authentication. | That Saleor's generic action-required state preserves the exact Adyen result-code name. |
| [Adyen Browser 3DS2 integration](https://docs.adyen.com/online-payments/classic-integrations/classic-api-integration/3d-secure-authentication/native-3ds2/browser-based-integration) | Challenge flow | A `ChallengeShopper` result instructs the integration to create a challenge flow; it may follow the initial payment request or device-fingerprint result. | That the archived `3dali.php` response took this exact path, because the file does not parse the underlying result code or action object. |
