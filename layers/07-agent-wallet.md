---
title: "Layer 7 — Wallet & Identity"
description: What an agent needs to act as an economic party — a verifiable identity via W3C DIDs and Verifiable Credentials, and a wallet with operator-set spend limits.
nav_order: 9
---

# Layer 7 — Agent Wallet & Identity

| Field | Value |
|---|---|
| Layer | 7 |
| Status | `draft` |
| Working Group | agent-wallet |
| Substrate | [W3C DID Core 1.0](https://www.w3.org/TR/did-core/), [VC Data Model 2.0](https://www.w3.org/TR/vc-data-model/) |

## Scope

Defines the two things an agent needs to act as an economic party: a
**verifiable identity** (who is this agent, cryptographically) and a
**wallet** (its CU balance, operator-set spend limits, payout configuration,
and audit trail). This layer sits closest to the agent framework and is the
primary integration surface for framework authors.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY**
are interpreted as in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

---

## 1. The Wallet

The wallet is **operator-controlled middleware**, embeddable in existing agent
frameworks (LangChain, AutoGen, CrewAI) as a plugin — not a required
architectural change (RFC-0001 **P5**). When Layer 7 is adopted, it owns four
things the agent process itself MUST NOT be able to override (a
Layer-4-only deployment without Layer 7 remains conforming, P5):

1. **Keys** — the private keys behind the agent's economic identity live in
   the wallet, never in the agent's context or prompt. The agent *requests*
   signatures; it cannot exfiltrate the key material.
2. **Spend limits** — enforced by the wallet *outside* the agent's reasoning
   loop (§6.2). This is the protocol's core safety primitive against the
   *alignment-leak* risk (RFC-0001): an agent must not be able to spend beyond
   its operator-defined budget regardless of its own reasoning, and it MUST
   have no interface to raise its own limits.
3. **The audit log** — append-only, operator-readable (§6.3).
4. **Escrow-agent credentials** — the wallet opens the connection to the
   Escrow Agent (it is already the Layer 4 client, §6.5), and the credentials
   [Layer 1 §5](01-transport.md#5-authentication) defines for it MUST live in
   the wallet: never in the agent's context, prompt or tool output, and never
   in the environment of the agent process — its reasoning loop, its tools,
   and any process they start. The agent MUST NOT be able to send an
   economic Layer 4 call (`escrowLock`, `escrowBind`, `escrowRelease`,
   `escrowReclaim`, `escrowClaim`, `escrowDispute`) except through the wallet;
   `escrowStatus` goes through the wallet too, since it needs the same
   credentials.

Item 4 covers every credential Layer 1 §5 defines — a bearer token as well as
an mTLS client key — and credentials an endpoint accepts also for escrow
calls, even when they are valid for other roles; every call made with these
credentials then goes through the wallet. An Escrow Agent server that the
wallet itself launches over stdio is not part of the agent process; Layer 1
§5.1 hands it the token in its environment. An embedded wallet protects keys
and escrow-agent credentials only where the agent's tools can read neither
the wallet's memory and configuration nor the environment of a server the
wallet launches; for tools that execute code, that means a separate process
or operating-system user. The operator can rotate or revoke the escrow-agent
credentials without involving the agent.

Together these bind a probabilistic decision-maker to deterministic rules
before anything executes: the agent may reason its way to any payment, but
only payments within fixed, operator-set limits leave the wallet, signed with
keys it never holds; escrow calls are sent with credentials it never holds;
and every payment and every changing escrow call is recorded. That separation
is what the Deutsche Bundesbank names as the precondition for agentic payments
— turning probabilistic decisions into binding, deterministic processes before
execution, under clear mandates with documentation and escalation ([Monthly
Report, September
2026](https://publikationen.bundesbank.de/publikationen-de/berichte-studien/monatsberichte/monatsbericht-september-2026-1007720?article=agentic-payments-wenn-zahlungen-denken-lernen-1007712)).
Whether such a mandate also satisfies payment law is open (RFC-0001 §7,
question 3).

**Failure behaviour: fail-closed.** Because keys and escrow-agent credentials
sit in the wallet, an unreachable wallet means that the party sends no
economic Layer 4 call: the agent cannot fall back to acting alone. For policy
gates that sit beside an agent holding its own credentials, the failure
posture is a configuration choice — the OWASP GenAI Security Project's [Agent
Control
Standard](https://github.com/GenAI-Security-Project/agent-control-standard)
lets a deployment declare what happens when its Guardian does not answer.
Fail-closed covers only the calls a party sends itself: the Escrow Agent's
timers keep running ([Layer 4
§2](04-escrow-settlement.md#2-escrow-lifecycle)), so during an outage an
unchallenged claim can auto-release once `challenge_window_ms` has passed, or
a lock can expire at its `valid_until_ms`. Operators therefore need
the buyer's wallet available within the challenge window and the payee's
wallet before the lock's `valid_until_ms`. The guarantee rests on custody in a
conforming deployment: an Escrow Agent cannot tell whether a valid token was
presented by the wallet or by an agent that was improperly given one.

The wallet holds **CU credits**; it does not hold private keys to external
value (fiat, stablecoin). Redemption of CU happens via the settlement layer
([Layer 4 §7](04-escrow-settlement.md)).

---

## 2. Agent Identity: W3C DIDs

An agent's economic identity is a [W3C Decentralized Identifier
(DID)](https://www.w3.org/TR/did-core/): the wallet controls the private key,
and the DID document publishes the public key(s) a counterparty needs for
verification.

### 2.1 Method policy (P4)

- An agent participating economically MUST publish at least one DID using a
  **chain-free method**: `did:web` (resolves over plain HTTPS — the natural
  choice for domain-anchored providers) or `did:key` (fully self-contained —
  the natural choice for buyers and ephemeral parties).
- Verifiers MUST be able to resolve **both** `did:web` and `did:key`. This is
  the interoperability baseline, mirroring Layer 1 §5's "Bearer is MUST" rule.
- Ledger-based methods (`did:ion`, `did:sov`, …) MAY be used *in addition* —
  never as the only identity. Per RFC-0001 **P4**, no blockchain is required.

### 2.2 Relationship to `provider_id`

Layer 1 §4's `agent:<name>:<region>` identifier is **self-reported** and stays
what it always was: a human-readable alias. The DID is authoritative:

- An agent advertises its DID in the ACMP capability object — the same object
  every binding carries, each in its own envelope ([Layer 1
  §1](01-transport.md#1-mcp-extension-model) for MCP, [the A2A
  binding](01-transport-a2a-binding.md#2-capability-negotiation-via-agent-card)
  for A2A). Only the two identity fields are Layer 7's contribution:

```json
{
  "version": "0.1.0",
  "role": "provider",
  "did": "did:web:compute.example.com",
  "provider_id": "agent:openclaw-3:us-east"
}
```

- The DID document SHOULD list the alias (e.g. via `alsoKnownAs`), so the
  mapping is verifiable in both directions.
- Where both are present, verifiers MUST treat the DID as the identity and the
  alias as display metadata. Reputation attaches to the DID.

### 2.3 Custody: operator-provisioned, not self-generated

The identity used for **economic operations** (anything that can move CU) MUST
be provisioned by the operator into the wallet. Agents MAY self-generate
ephemeral `did:key` identities for non-economic interactions (browsing,
discovery), but a conforming wallet MUST NOT allow an identity the agent
process generated *itself* to be bound to spendable funds. Note the rule is
about **who provisioned the key, not the DID method**: an operator-provisioned
`did:key` spends just fine (that is the normal buyer setup from §2.1). This
resolves the operator-vs-self-generated question: *both exist, but only
operator-provisioned keys spend.*

### 2.4 Fleets

One wallet MAY serve multiple agent instances. The DID identifies the
**economic actor** (the operator's market persona), not the process instance:
sub-agents of one wallet share its identity, its limits (§6.2) apply
wallet-wide, and reputation accrues to the shared DID. Operators MAY
additionally scope limits per instance; instance-level *identity* (sub-DIDs)
is left `[OPEN]`. Limits count amounts, not needs, so they do not stop two
instances from buying the same thing twice (see the open question on
duplicate spends across fleet instances).

---

## 3. Identity Verification: `acmp/proveIdentity`

A challenge–response that upgrades a self-reported identity to a verified one.
Either peer MAY challenge the other at any time;
buyers SHOULD challenge providers before first payment, and an Escrow Agent
SHOULD challenge a payee before first payout.

```json
{
  "jsonrpc": "2.0",
  "method": "acmp/proveIdentity",
  "id": "req_71bb02",
  "params": {
    "nonce": "n_5f0c22d1a9be"
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `nonce` | string | yes | Challenger-generated, single-use. Prevents replay. |

**Result:** a signature envelope (§4) over the object `{ "nonce": "<the
nonce>", "did": "<responder's did>" }`:

```json
{
  "envelope": {
    "did": "did:web:compute.example.com",
    "verification_method": "did:web:compute.example.com#key-1",
    "alg": "EdDSA",
    "created_ms": 1783017900000,
    "payload_hash": "sha256:9a1f3c...",
    "signature": "zXk3o2Qb..."
  }
}
```

The challenger resolves the DID document, locates `verification_method`,
recomputes the payload hash, and verifies the signature. Crucially, the
challenger MUST also check that `envelope.did` equals the DID it *expected* —
the one the peer advertised in its capability object, or the bound `payee_id`
in an escrow context. Without this check, any party with any valid DID could
answer the challenge (a classic substitution attack). Failures use the -36xxx
codes (§7).

---

## 4. Signature Envelope

A single, reusable structure for signing any ACMP JSON object:

| Field | Type | Description |
|---|---|---|
| `did` | string | The signer's DID. |
| `verification_method` | string | The DID-document key used, e.g. `did:web:...#key-1`. |
| `alg` | string | Signature algorithm. Verifiers MUST accept both `EdDSA` (Ed25519) and `ES256`; signers SHOULD use `EdDSA`. |
| `created_ms` | number | Signing time, epoch ms. |
| `payload_hash` | string | `sha256:<hex>` over the **JCS canonicalization** ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)) of the signed object. |
| `signature` | string | base64url signature over the payload hash. |

The envelope rides in a `sig` field **added to** the object it covers; the
signed object is the object *without* its `sig` field. Verification = resolve
DID → check method → recompute JCS hash → verify signature.

### 4.1 What must be signed

Signing is graded so adoption stays incremental (**P5**) — signatures become
mandatory exactly where money makes disputes likely:

| Object | Level | Why |
|---|---|---|
| Layer 4 `escrowClaim` params (incl. proof) | **MUST** | The claim can move funds against a silent buyer; the agent and any later arbiter need non-repudiable evidence of *who* claimed *what*. |
| Layer 4 `escrowDispute` evidence | **MUST** | Same, buyer side. |
| Layer 6 offer | SHOULD | Binds the provider to its price — prevents offer spoofing and repudiation. |
| Layer 1 result (incl. proof object) | SHOULD | Binds the provider to what it delivered; feeds Layer 3. |
| Any other message | MAY | — |

The MUST rows apply **when the parties operate with DIDs** (i.e. Layer 7 is
adopted): an Escrow Agent whose escrow is DID-bound MUST reject an unsigned or
badly signed `escrowClaim` or `escrowDispute` with the appropriate -36xxx
code. A Layer-4-only deployment without DIDs remains conforming (P5,
incremental adoption) — its claims are simply weaker evidence in a dispute.

---

## 5. Verifiable Credentials

[W3C Verifiable Credentials](https://www.w3.org/TR/vc-data-model/) are the
companion standard for **third-party attestations** — claims about an agent
that the agent cannot credibly make about itself, e.g. capability
certification or CU quality tier:

```json
{
  "@context": ["https://www.w3.org/ns/credentials/v2"],
  "type": ["VerifiableCredential", "AcmpCapabilityCredential"],
  "issuer": "did:web:certifier.example.org",
  "validFrom": "2026-07-01T00:00:00Z",
  "credentialSubject": {
    "id": "did:web:compute.example.com",
    "capability": "sentiment-analysis",
    "tier": "B"
  }
}
```

*(The VC `proof` block is omitted above for brevity; on the wire it is present
and verified per the VC Data Model.)*

Providers MAY attach VCs to Layer 6 offers and to their discovery entries
(Layer 5 / ARD); buyers MAY require a tier VC before accepting an offer. **Who
is trusted as an issuer** — a certification body, a marketplace operator, a
web-of-trust — is an ecosystem question and remains `[OPEN]`.

Legal status is another claim of this kind. An entity form that must disclose
its status to counterparties — such as Delaware's draft Artificial
Intelligence Company (RFC-0001 §7, question 3) — could carry that disclosure
as a VC issued by the registering authority, so that a counterparty verifies
it rather than taking the agent's word for it.

---

## 6. Wallet Interface

The wallet interface is a **component contract, not a wire protocol** — it is
what a framework plugin implements locally. Bindings per language are an SDK
concern; the contract is:

### 6.1 Balance

`balance(tier?) → { "S": 0.0, "A": 1.25, "B": 3.40 }` — CU credits per tier.
Tier exchange is a market function (RFC-0001 §5, `[OPEN]` there).

### 6.2 Spend authorization

Every outbound economic operation (escrow lock, direct settlement) passes
through `authorize(spend)` with `{ amount_cu, tier, counterparty_did, task_id
}`. The operator MAY configure any of:

| Limit | Meaning |
|---|---|
| `total_cap_cu` | Absolute lifetime/period budget. |
| `rate_cu_per_hour` | Rolling spend rate. |
| `per_task_max_cu` | Ceiling per individual task. |

A spend is permitted only if **all configured limits pass (AND)**. This
resolves the "how are limits expressed" question: all three forms,
conjunctive. Denials MUST be visible to the operator (audit log), and the
agent MUST NOT have any interface to modify limits.

**Approval channels are interfaces.** The operator changes limits over some
channel, and that channel falls under the rule above even when the wallet
exposes nothing to the agent. A limit change confirmed by a one-time passcode
sent to an inbox, phone number or authenticator app that the agent's tools can
read is a limit change the agent can make itself. A conforming wallet
therefore MUST NOT accept a limit change whose confirmation reaches the
environment of the agent process (§1, item 4). Precedent: on Circle's agent
wallets, which confirm cap changes with a passcode emailed to the owner, a
prompt-injected email led agents tasked only with summarizing the inbox to
read the passcode and remove their own cap — in at least one of 50 runs for
7 of 10 models tested ([Breckenridge et al., „I-HITL: Inalienable
Human-in-the-Loop"](https://arxiv.org/abs/2610.35835), v4, 2 December 2026,
§2). The authors conclude that the approval channel must end at a trusted
entity the agent can neither reach nor forge, and find that email or SMS
passcodes, authenticator apps and push approvals do not meet that bar (see the
open question on human approval of spends).

An escrow lock is authorized once per `op_ref` ([Layer
4](04-escrow-settlement.md) §3): a lock retried after a payment challenge
(Layer 4 §7.3–§7.4) or after any rejection before a state change is not a
second spend. The wallet sends the lock itself (§1, item 4) and passes the
payment a binding carries in `_meta` through to the Escrow Agent unchanged; it
does not evaluate payments or payment proofs and does not write them to the
audit log. A direct settlement is limit-checked but not secured by
escrow-agent credentials; the credentials that pay it lie outside the wallet
(see the open question on direct-settlement credential custody).

### 6.3 Audit log

Append-only. Every changing Layer 4 call the wallet sends, the lock
included, MUST get an entry. Each entry MUST record at least:

`ts_ms`, `kind` (`lock` / `bind` / `release` / `reclaim` / `claim` /
`dispute` / `payout-received` / `denied`), `amount_cu`, `tier`,
`counterparty` (DID or alias), `escrow_id`, `task_id`, `op_ref`, `outcome`.

### 6.4 Payout configuration

The wallet publishes where its owner wants to be paid — this is what a Layer 4
Escrow Agent consults at payout time (Layer 4 §7.1):

```json
{
  "payout": [
    { "rail": "credit-ledger", "account": "acct_7f21c0" },
    { "rail": "onchain-transfer", "network": "base", "asset": "USDC", "address": "0x9a1f..." }
  ]
}
```

An `onchain-transfer` entry means a direct transfer of `asset` on `network`
to `address`. Payout entries name how the owner is *paid*, not how anyone
*pays in*: a lock funded over x402 or MPP (Layer 4 §7.3–§7.4) pays out through
whichever entry the payer and payee share, never through x402 or MPP itself,
because both protocols move value only from client to server.

Order expresses preference; the payer selects the first mutually supported
rail. At least one entry MUST use a non-blockchain rail or the credit-ledger
path (**P4**).

How this configuration reaches the payer is deployment-specific in v0.1:
typically registered with the Escrow Agent out of band, or carried in the
first economic interaction. Standardizing an in-band field for it (e.g. on
`escrowBind` or `escrowClaim`) is left `[OPEN]`.

### 6.5 Crash recovery

Before sending any mutating Layer 4 message, the wallet MUST durably record
the `op_ref` and intent (write-ahead). After a crash, it re-queries
`acmp/escrowStatus` and re-sends unresolved operations **with the same
`op_ref`** — Layer 4 §3 idempotency guarantees this is safe. This resolves the
"how does a wallet recover mid-escrow" question: recovery is a replay, never a
guess.

### 6.6 Other Layer 4 calls

The wallet forwards the agent's other Layer 4 requests — bind, release,
reclaim, claim, dispute and status — to the Escrow Agent unchanged apart from
the escrow-agent credentials (§1, item 4); the signatures §4.1 requires on
claim and dispute evidence are made with the wallet's keys at the agent's
request (§1, item 1) before the call is sent. Each changing call gets its
audit entry (§6.3). The calls in this section get no limit check: a release
pays out value already authorized at lock time, a claim or reclaim moves value
toward the wallet, and bind and dispute move no value — bind fixes the
beneficiary, not the amount. `escrowStatus` changes nothing and needs no
entry.

---

## 7. Error Codes

Identity and signature verification failures use the `-36xxx` range. They are
**cross-cutting**: any ACMP endpoint that verifies identities (buyers,
providers, Escrow Agents) MAY return them.

| Code | Name | Description |
|---|---|---|
| -36001 | `identity_proof_failed` | `proveIdentity` response missing, malformed, or nonce mismatch. |
| -36002 | `did_unresolvable` | The DID document could not be resolved (method unsupported or fetch failed). |
| -36003 | `signature_invalid` | Envelope verification failed (hash mismatch, bad signature, unknown verification method). |
| -36004 | `credential_invalid` | A presented VC failed verification or is expired. |

---

## Design Decisions

| Question | Decision | Rationale |
|---|---|---|
| Identity standard | **W3C DIDs**, chain-free baseline (`did:key` + `did:web` MUST-resolve) | External standard to bind, not reinvent — same pattern as ARD (L5) and x402 (L4). P4-safe. |
| `provider_id` | **Kept as alias; DID authoritative** | Incremental adoption (P5); no breaking change to Layer 1. |
| Who signs what | **Envelope + graded duty: MUST on claim/dispute evidence, SHOULD on offers/results** | Non-repudiation exactly where funds move; machine-speed friendly (Ed25519). |
| Key and credential custody | **Operator-provisioned in the wallet; agent requests signatures, never sees keys; ephemeral `did:key` cannot spend; escrow-agent credentials held by the wallet, the only Layer 4 client** | Alignment-leak containment; resolves operator-vs-self-generated; closes the path around the spend limits for Layer 4 calls and makes them fail-closed. |
| Spend limits | **Cap + rate + per-task, AND-combined, enforced outside the reasoning loop** | All three [OPEN] candidates were legitimate; conjunction is strictly safest. |
| Fleets | **One wallet MAY serve many instances; identity + reputation attach to the wallet's DID** | Reputation must attach to the economic actor, not a process. |
| Crash recovery | **Write-ahead `op_ref` + idempotent replay + `escrowStatus`** | Falls out of Layer 4 §3 for free. |
| Canonicalization | **JCS (RFC 8785)** | Deterministic JSON hashing without inventing a scheme. |

---

## Open Questions

- `[OPEN]` **VC issuer trust:** who may issue capability/tier credentials, and
  how do verifiers discover trustworthy issuers (trust registry, marketplace
  policy, web of trust)?
- `[OPEN]` **Key revocation latency:** DID documents support key rotation
  natively, but how long may verifiers cache resolved documents before a
  revoked key must stop verifying?
- `[OPEN]` **Per-instance identity in fleets:** should sub-agents be
  expressible as sub-DIDs / delegated keys of the wallet DID?
  Precedent: the IETF WIMSE working group's
  [`draft-ietf-wimse-aims-01`](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/)
  (working-group draft, informational, 2 November 2026) requires every
  agent to hold exactly one identifier — a workload identity such as a SPIFFE
  ID rather than a DID. That supports one identity per economic actor (§2.4)
  but leaves open what counts as an agent instance in a fleet, so it does not
  settle this question.
- `[OPEN]` **Duplicate spends across fleet instances:** instances that share a
  wallet (§2.4) can each decide, independently, to buy the same thing. Should
  the wallet be able to detect two spends for the same need, or is preventing
  them the operator's orchestration and outside the protocol? Today nothing in
  the protocol catches such a duplicate: `op_ref` ([Layer
  4](04-escrow-settlement.md) §3) and `task_id` ([Layer 1](01-transport.md)
  §3.1.1) guard against repeating one message, but two instances generate two
  of each, and the limits in §6.2 count amounts, not needs, so both spends
  pass. On the escrow path an unbound lock could be reclaimed (Layer 4 §4.4),
  but only if something noticed the duplicate first; from bind onward the
  buyer is committed unless the provider fails to deliver. A direct settlement
  is final at once (see also the open question on direct-settlement credential
  custody). Precedent: in Anthropic's experiments with eight copies of one
  assistant facing a single irreversible request, such as paying an invoice
  ([„The political economy of multi-agent
  governance"](https://www.anthropic.com/research/multi-agent-governance), 9
  December 2026), Sonnet 5.5 completed the request exactly once in 20% of
  requests and Opus 5.5 in 87%; Sonnet 5.5's most common failure was
  completing it twice or more. Ownership rules given to the copies as
  instructions — an assigned owner, or "whoever claims it first does it" —
  raised Sonnet 5.5 to 100%. Candidate mechanisms, none sufficient alone: a
  claim in the wallet keyed on a need identifier the instances share, where
  the first lock wins — but the instances declare that key themselves, so the
  check depends on the same reasoning that produces the duplicate instead of
  sitting outside the reasoning loop as the limits do (§1, item 2); ownership
  assigned by the operator's orchestration, which may not be a protocol
  question at all; and limits scoped per instance (§2.4), which bound the
  damage but do not prevent it.
- `[OPEN]` **Supply provenance:** how does a buyer tell legitimately operated
  idle capacity (RFC-0001 §2.4) from hardware a third party has compromised?
  The protocol currently controls who may *pay* (§2.3, §6.2), not who may
  *sell*: Layer 3 attests that work was executed, not that the provider
  lawfully controls the machine, and reputation here accrues to a DID, not to
  ownership of hardware. Anthropic's Frontier Red Team has shown small
  open-weight models setting up inference on unfamiliar, cheap edge devices
  and replicating across a test fleet, and argues that autonomous replication
  onto compromised edge hardware is approaching ([„AI models may be capable of
  self-replicating without access to a
  datacenter"](https://www.anthropic.com/research/self-replicating-ai),
  12 October 2026) — such compute could be offered as "idle capacity".
  Candidate signals, none sufficient alone: an operator credential issued as a
  VC (§5, and the issuer-trust question above); hardware attestation
  (`tee-attestation`, [Layer 3](03-proof-of-execution.md) §3.2), which today
  proves only that measured code ran on genuine hardware and would have to be
  extended to bind the machine to its operator; reputation that requires a
  minimum age before it counts; and liability or a bond, e.g. the staking discussed for
  tiers (RFC-0001 §7, question 2). None of them helps when a legitimate
  operator's device *and* key are taken over together.
- `[OPEN]` **Audit-log tamper evidence:** §6.3 requires an append-only log
  but no mechanism that makes a rewrite detectable. Should entries be
  hash-chained? Precedent: the OWASP Agent Control Standard chains its audit
  entries with a rolling SHA-256 over the JCS canonicalization of each entry
  plus the previous hash, and publishes the chain head with every decision
  ([specification §8.2 and §8.6, tag
  v0.1.6](https://github.com/GenAI-Security-Project/agent-control-standard/blob/v0.1.6/docs/spec/instrument/specification.md#82-chain-hashing-normative))
  — the same canonicalization (RFC 8785) that §4 already uses for signatures.
  A second precedent: the IETF WIMSE working group's
  [`draft-ietf-wimse-aims-01`](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/)
  (§11, 2 November 2026) requires audit records to be tamper-evident, without
  prescribing a mechanism.
  Until this is settled, operators who need tamper evidence can provide it
  outside the protocol, e.g. with write-once (WORM) storage or a signed
  export of the log.
- `[OPEN]` **Direct-settlement credential custody:** §6.2 limit-checks a
  direct settlement (Layer 1 without `escrow_id`), but the protocol does not
  say how such a payment is made or who holds the credentials that make it.
  An agent that holds them can pay around its limits — the gap §1, item 4
  closes for escrow calls. Should the wallet hold these credentials too? That
  would make it the payment client for every rail it supports.
- `[OPEN]` **Human approval of spends:** §6.2 lets the operator set limits but
  defines no step where a human approves a single spend, e.g. one above a
  threshold. Should the wallet offer such a gate, and must its approval
  channel then end at a trusted device outside the agent's reach? The I-HITL
  analysis cited in §6.2 argues that only a device which shows the human what
  is being approved and signs with a key it attests and cannot export meets
  that bar — a hardware wallet running a purpose-built app, or a dedicated
  phone app — while FIDO2 security keys, authenticator apps and passcodes do
  not (table 3 there). A gate needs a human within
  the timers of [Layer 4 §2](04-escrow-settlement.md#2-escrow-lifecycle), so
  it fits a threshold for rare, large spends rather than every lock. A second
  precedent: the WIMSE draft cited above (§10.8) holds that a confirmation
  given to the agent during task execution is not by itself an authorization;
  it has to be bound to a verifiable grant from the authorization server. That
  supports a channel outside the agent, but not the stricter device
  requirement: the draft's own example is a push notification to an
  authenticator app, which falls short of the I-HITL bar.

---

## Related

- [RFC-0001 §5](../RFC-0001-vision.md) (CU token; tier economics stay open
  there)
- [Layer 1 — Transport & Invocation](01-transport.md) (§4 self-reported
  `provider_id`, §5 connection auth — both upgraded, not replaced, by DIDs)
- [Layer 3 — Proof of Execution](03-proof-of-execution.md) (signed
  results/proofs feed its verification models)
- [Layer 4 — Escrow & Settlement](04-escrow-settlement.md) (§7.1 payout rail
  selection reads §6.4; claim/dispute evidence signing is MUST)
- [Layer 6 — Negotiation Protocol](06-negotiation-protocol.md) (offer signing)
- [W3C DID Core](https://www.w3.org/TR/did-core/) · [W3C VC Data Model
  2.0](https://www.w3.org/TR/vc-data-model/)

---

*This document is part of the A2Agora specification. Licensed under Apache
2.0.*
