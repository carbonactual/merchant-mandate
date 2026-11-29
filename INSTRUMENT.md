# Mandate Evidence Instrument v1

A fourteen-question diagnostic for the two parties who absorb loss when an AI agent buys the wrong thing: the merchant who shipped it, and the processor who authorized it.

## The gap it measures

Agent payments moved from demo to production in November 2026. The published terms leave three things unresolved: delivery and returns stay with the merchant, card dispute rights are preserved, and nothing states who bears the loss when the purchase was authorized but the agent's judgment was wrong. Google's AP2 signs what was authorized. It cannot sign what was intended.

So the deciding question in any dispute is evidential, not moral: what was the agent told, what was it permitted, what did it see, and which written rule allocates the loss. This instrument scores whether that file exists before you need it.

## Structure

Fourteen questions per view, twelve shared and two specific to each side.

| Domain | Questions | What it tests |
|---|---|---|
| Mandate | 3 | Written scope, verbatim intent, per-order record |
| Authority | 3 | Server-side limits, category encoding, instant revocation |
| Evidence | 3 | Decision snapshots, append-only logs, independent replay |
| Dispute | 3 | Loss allocation, chargeback taxonomy, returns routing |
| Governance | 3 | Human review thresholds; desk and partner acceptance |

Each answer scores 0 (absent), 1 (partial), or 2 (evidenced). The percentage maps to four bands.

## Bands

| Band | Score | Reading |
|---|---|---|
| Uninsured | 0-40 | Nothing to show. You are arguing from memory. |
| Exposed | 41-60 | Fragments of proof. The seam will be found. |
| Defensible | 61-80 | Authorization and sight are provable; allocation is the weak point. |
| Court-ready | 81-100 | The file could go to an issuer, a regulator or a judge as it stands. |

## Evidence index

The instrument names the artifact behind each weak answer, in the order an examiner or issuer asks for it:

1. Mandate template with one signed, dated example
2. Intent capture schema with a worked example
3. Control description plus a test showing a limit refused
4. Category and product restriction matrix, current version
5. Revocation test log with timestamps
6. Decision snapshot schema
7. Log architecture note plus a replay sample
8. Replay procedure, one page
9. Loss allocation clause
10. Chargeback taxonomy mapped to evidence
11. Returns routing map
12. Review threshold policy plus a sample record
13. Merchant view: desk runbook for agent-order queries; partner acceptance letter
14. Processor view: know-your-agent binding record; pre-authorization verification trace

## Ladder

Free self-test, then a single-merchant or single-processor pilot at NGN 2.5m, then the full evidence pack at NGN 9.6m, then a monthly retainer that keeps the file current as agent traffic grows. Every completed test is a benchmark row; the rows compound into a published index, which is where the pricing power sits.

## Boundary

This diagnostic measures the shape of evidence. It does not certify compliance, does not give legal advice, and does not state what any regulator will require. Loss allocation is a commercial contract question first and a legal one second. On data, the instrument is static and stores nothing: answers never leave the browser, which keeps it clear of NDPA obligations for a test that asks about controls rather than customers.

Sources for the underlying gap: Fortune, 21 November 2026, "Your AI agent has a wallet. Who answers for its decisions?"; Google AP2 mandate specification.
