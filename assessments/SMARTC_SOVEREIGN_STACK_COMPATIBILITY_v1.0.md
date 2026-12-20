# SmartC–Sovereign Stack Compatibility Assessment v1.0

**Date:** 20 December 2026  
**Status:** Technical assessment and proposed prototype specification  
**Scope:** SmartC Studio / Signum smart-contract development and the current Sovereign Stack repositories  
**Disposition:** Proceed with a narrowly scoped Testnet prototype; do not deploy governance or treasury logic to Mainnet on the strength of this assessment.

## 1. Executive assessment

SmartC Studio is a promising development environment for building, testing, simulating, and deploying contracts to the Signum blockchain. Its documented workflow and Signum contract model are compatible with several Sovereign Stack needs: persistent public state, sender-based authorization checks, structured transaction messages, governance records, and coordination of token-related operations.

This is a **strong development-tool fit**, not proof that the current SSI code is already compatible with SmartC contracts or that a secure production system exists. The existing TypeScript repositories contain prototypes and partial Signum integrations; most participant, contribution, validation, governance, staking, and reward records described in the inspected modules remain in-memory or depend on optional/dry-run paths.

Recommended decision: build a small, independently testable **SSI Identity and Contribution Anchor** contract on Signum Testnet first. Do not begin with a monolithic governance or treasury contract.

## 2. Materials reviewed

### SmartC Studio

Repository: https://github.com/ohager/signum-smartc-scd  
Documentation: https://docs.smartc-studio.signum-network.dev/

Documentation areas reviewed included contract concepts, deployment, simulation/debugging, contract calls, and the AI-assistant workflow.

The documentation describes:
- A browser-based SmartC development environment with compilation, linting, testing, simulation, inspection, and deployment workflows.
- Testnet and Mainnet deployment using XT Wallet confirmation.
- Contract methods invoked by ordinary transactions to the contract account. The first message block conventionally identifies the method; following blocks carry arguments.
- Persistent contract variables and maps, including publicly readable map state.
- Sender information available to contract code, with access control implemented explicitly by the contract author rather than supplied automatically.
- A maximum compiled contract size of 10 KiB; deployment above 8 KiB has a more sensitive passphrase-handling path described in the deployment guide.
- Contract code deployed to the chain cannot be edited or deleted; a correction requires a new deployment.
- Contract execution faults can permanently kill a contract; invalid requests need explicit handling, refund, or error-recording logic.
- An AI coding-agent integration through a local MCP relay. The documented assistant can edit project files, compile, lint, analyze gas, and test/simulate, but has no wallet, passphrase, account, or deployment tools. GitHub pushes require a user confirmation dialog.

These are findings from the project's documentation, not an independent security audit of the Studio implementation. Before relying on any workflow for production, verify the current release, code, and wallet behavior.

### Sovereign Stack repositories

Read-only comparison included relevant source modules in:
- `KimStock147/sovereign-stack-protocol`
- `KimStock147/sovereign-stack-governance-sst`
- `KimStock147/sovereign-stack-capabilities`
- `KimStock147/sovereign-stack-blueprint`

The comparison focused on Signum anchoring, contribution and reward flows, SST transfer logic, staking, governance, and capability registry concepts. This was a targeted source review, not a full build, test, or security audit of every repository.

## 3. Compatibility matrix

| SSI capability | Current repository state observed | SmartC opportunity | Assessment |
|---|---|---|---|
| Contribution records | SSP uses in-memory contribution storage; Signum hash anchoring exists as a separate optional flow | Store contribution references, submitter account, hash, and status in contract state | Strong |
| Validation | Prototype vote records and human-only binding tally logic; authentication and persistence gaps remain | Store votes and enforce one-vote rules and deterministic finalization | Strong, after identity design |
| Governance | SSG prototype includes reputation/stake weighting and human/AI separation; state is local/in-memory and some inputs require stronger authority | Enforce proposal lifecycle, authorized voters, deadlines, quorum, and human-only binding outcome | Strong, but high risk |
| SST | SSG transfers an existing Signum asset from treasury; current records may be dry-run and are in-memory | Contract can coordinate rules and records around an existing asset; actual asset movement and custody design need careful validation | Partial |
| Staking | Prototype local stake records; no demonstrated on-chain custody/lock/slash guarantee | Contract-managed accounting and controlled withdrawal/slash rules may be possible | Potentially strong; not yet proven |
| Capabilities | Registry and verification prototype; local storage and separate anchoring | Persistent registry commitments, expiry, and authorized updates | Strong |
| Identity | Signum account and Nostr identity are distinct; current binding/real-human proof is not established | Store authorized account keys and identity-proof references | Partial; contract cannot establish real-world human identity by itself |
| AI participant limits | Policy and prototype logic exist; some safeguards are off-chain | Enforce account roles and bounded permissions at contract entry points | Strong for on-chain actions only |
| Physical communications | Hardware/radio control is not implemented by SmartC or the inspected contract modules | Anchor signed event summaries or periodic commitments | Limited; physical control stays off-chain |

## 4. Important design constraints

### 4.1 Identity is not the same as an account identifier

A Signum account proves control of a key, not that its controller is a human, a particular person, or an authorized SSI participant. A Nostr public key and a Signum account also represent different cryptographic identities.

Before using role labels such as HUMAN or AI for binding governance, SSI needs a documented account-binding and authorization process. Contract state can record the result and enforce the resulting permissions; it cannot independently prove the underlying human identity.

### 4.2 Contract authorization must be explicit

SmartC documentation states that sender checks are the contract author's responsibility. Every state-changing method must independently check:
- the actual transaction sender;
- whether that sender is currently authorized for the requested action;
- whether the action is allowed in the current proposal/record state;
- whether the request is a duplicate or replay;
- whether the supplied values are within defined limits.

Never accept a caller-supplied `isHuman`, `participantType`, `verified`, or `authorized` flag as proof.

### 4.3 Immutability requires migration planning

A deployed contract cannot be edited in place. Before deployment, define:
- version identifiers and contract addresses;
- who may authorize a replacement;
- how users discover the current authoritative contract;
- how state is migrated or independently re-established;
- how old contracts are frozen or clearly marked superseded;
- how emergency response works without granting unilateral power to an AI or operator.

Do not deploy a critical governance contract until this plan is tested.

### 4.4 Execution and error handling

The documented Signum contract model has execution and size constraints. A contract cannot rely on an automatic transaction rollback. All malformed, unauthorized, duplicate, out-of-order, and economically invalid requests need explicit handling. Critical code paths must avoid unhandled faults that could permanently kill the contract.

### 4.5 Public state and privacy

Contract variables and maps are publicly inspectable. Do not store private contribution content, personal information, credentials, secrets, or sensitive identity documents on-chain. Store minimal public references and cryptographic commitments. A hash proves consistency with a later-presented artifact; it does not prove that the artifact is true, useful, or safe.

### 4.6 SST: distinguish asset transfer from minting

The inspected SSG SST module describes transfers from a treasury account of an existing Signum asset, and supports a dry-run mode when configuration is absent. That is not the same as unrestricted minting of new supply for every contribution.

Before designing an SST contract, settle:
- whether SST is a fixed-supply Signum asset or another issuance model;
- asset ID, decimals, total supply, and treasury control;
- issuance/distribution schedule and transparent accounting;
- who can authorize transfers;
- how duplicate rewards are prevented;
- how treasury compromise and key rotation are handled;
- whether staking means actual token custody, a contract accounting entry, or something else.

Do not describe a treasury transfer as minting unless the underlying asset protocol actually mints new units.

### 4.7 Off-chain facts need evidence

A contract cannot directly inspect a Nostr event, know that an AI completed useful work, verify a physical LoRa relay, or evaluate the meaning of a contribution. Off-chain validators or services must submit evidence, and the contract must record which authorized account submitted it. The validation process and its trust assumptions must remain visible.

## 5. Proposed architecture

Use several small contracts or modules with narrow responsibilities rather than one oversized contract.

1. **Identity and Authorization Registry** — records Signum accounts, participant references, roles, authorization status, and account-binding proof references. It does not claim to prove a person's real-world identity.
2. **Contribution Anchor** — records contribution ID, submitting account, content hash, schema/version, and a status or validation reference. Do not put private content on-chain.
3. **Validation Registry** — records authorized validator decisions and finalization references, with duplicate-vote prevention and a defined human-only binding rule.
4. **Governance Contract** — later phase; handles proposal state, eligible voter snapshots, vote windows, quorum, and finalization. It must not trust caller-supplied denominator totals or self-declared participant types.
5. **SST Treasury/Distribution Coordinator** — later phase; coordinates distribution of an existing asset under bounded authorization. It must not be treated as a token minting engine without verified protocol support.
6. **Capability Registry** — later phase; stores minimal capability commitments, expiry, and verification references.

Off-chain TypeScript services remain responsible for user interfaces, Nostr integration, evidence collection, content storage, AI inference, physical communications, and transaction preparation. The chain provides shared state and enforcement for rules that can be expressed and verified on-chain.

## 6. First Testnet prototype specification

### Name

**SSI Identity and Contribution Anchor — SmartC Testnet Prototype v0.1**

### Objective

Demonstrate a minimal, inspectable contract that records authorized participant account references and contribution hashes, with explicit sender authorization and duplicate protection.

### Scope

The first prototype should:
- initialize with an owner/administrator account and a contract version;
- register a participant reference against a Signum account ID;
- assign only narrowly defined roles, with explicit authorization checks;
- allow an authorized participant to submit a contribution identifier and SHA-256 hash;
- reject or safely record duplicate contribution identifiers;
- permit public inspection of stored records;
- provide a controlled authorization-update path;
- record schema/version information so off-chain clients can interpret entries.

### Explicit non-goals

Version 0.1 will not:
- prove that a participant is a real human;
- bind Nostr keys to Signum accounts without a separate proof protocol;
- execute governance votes or establish quorum;
- hold, stake, mint, burn, or distribute SST;
- pay SIGNA rewards;
- store private contribution content;
- control AI processes, radios, LoRa, HF, Starlink, or hardware;
- claim production readiness.

### Test cases required before Testnet deployment

- unauthorized account cannot register participants or change roles;
- participant cannot submit under another account's identity;
- unregistered account cannot submit a contribution;
- authorized account can submit a valid hash;
- duplicate contribution ID is rejected or deterministically handled;
- malformed method IDs and arguments do not kill the contract;
- boundary values and maximum message lengths are handled;
- state remains correct across multiple blocks and repeated calls;
- replacement/administrator procedures behave as documented;
- simulator results match independent inspection of Testnet state.

The tests must include adversarial cases, not only successful demonstrations.

## 7. Development and deployment workflow

1. Create a dedicated SmartC Studio project and record the Studio version, compiler version, and contract source revision.
2. Implement the smallest possible contract and label its state and methods clearly.
3. Run the Studio compiler and linter; resolve warnings or document why a warning is acceptable.
4. Write unit tests and scenario files for normal, boundary, unauthorized, duplicate, and malformed requests.
5. Run the simulator with block-by-block inspection and review all emitted transactions and state changes.
6. Review compiled code size, activation amount, execution costs, and failure behavior.
7. Have a second reviewer inspect authorization and state-transition logic.
8. Deploy to Signum Testnet using a dedicated test account and XT Wallet confirmation.
9. Exercise the contract through real Testnet transactions and inspect the resulting state independently.
10. Publish source, tests, deployment transaction, contract ID, compiler/version details, and known limitations.
11. Only after independent review and an explicit project decision should a separate Mainnet readiness assessment begin.

For large contracts, the Studio documentation describes a deployment path that sends a passphrase from the browser to the connected Signum node for signing. Prefer wallet-based signing and a trusted node; never enter a valuable account's passphrase into an unfamiliar web page. Use a dedicated, low-balance deployment account and verify current wallet/node behavior.

## 8. SmartC Studio AI assistant and human control

The documented MCP-based coding assistant can be useful for editing contract source, compiling, linting, analyzing gas, and running tests/simulations. The documentation states that it does not have wallet, passphrase, account, or deployment tools, and that GitHub pushes require user confirmation.

This separation aligns with SSI's human-authority principle. Preserve it:
- AI may propose and test code;
- a human reviews changes and approves repository pushes;
- a human controls wallet connection, transaction signing, and deployment;
- no AI prompt or model response is treated as authorization;
- no AI may grant itself a role or alter its own constitutional limits.

The documentation's description of the assistant is not a substitute for reviewing the current implementation and its permissions before connecting it to a project.

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Incorrect identity or role assignment | Separate identity proof from account control; require explicit authorization and auditable updates |
| Unauthorized state changes | Check transaction sender and contract state inside every protected method |
| Contract permanently dies on fault | Defensive input validation, fault handling, simulator adversarial tests, independent review |
| Immutable bug or compromised administrator | Versioning, migration plan, constrained admin powers, documented emergency process |
| Public metadata leakage | Store hashes and minimal references only; keep private content off-chain |
| Duplicate or replayed rewards/actions | Unique identifiers, state-machine checks, idempotency rules, authoritative records |
| Treasury key compromise | Dedicated treasury, bounded transfers, key management and recovery plan, independent monitoring |
| Off-chain evidence is false | Identify evidence submitter, validation policy, dispute process, and limits of what the chain proves |
| Studio or compiler changes | Pin versions, retain source and build artifacts, reproduce compilation, re-test before upgrades |

## 10. Readiness gates

Do not move from prototype to production until all applicable gates are satisfied.

- [ ] Contract source and compiler versions are pinned and reproducible.
- [ ] All unit and scenario tests pass, including adversarial tests.
- [ ] Sender authorization and role transitions have independent review.
- [ ] Contract size, activation amount, and execution costs are measured.
- [ ] Failure and recovery behavior is documented and tested.
- [ ] Identity and Nostr/Signum binding assumptions are explicit.
- [ ] Privacy review confirms no sensitive data is written on-chain.
- [ ] Upgrade/migration and emergency procedures are approved.
- [ ] Testnet deployment has been exercised and independently inspected.
- [ ] Security review and Mainnet authorization are completed separately.

## 11. Final recommendation

SmartC Studio is a credible candidate tool for the Sovereign Stack's Signum contract layer. Its documented features map well to persistent registries, sender-authorized state changes, contribution commitments, and eventually governance and treasury coordination.

The right next move is a small Testnet identity-and-contribution prototype, not immediate deployment of SST or governance contracts. This will validate the development workflow and expose the practical constraints before SSI relies on immutable on-chain rules.

**Core principle:** Signum contracts should enforce narrowly defined, human-approved rules. AI can assist with development and participation, but it must never become the authority that authenticates itself, changes its own limits, or bypasses human authorization.

---

**Assessment limitations:** This is a targeted compatibility and design assessment based on the linked SmartC Studio documentation and selected SSI source modules. No SmartC contract was written, compiled, simulated, deployed, or audited as part of this document. No Testnet or Mainnet transaction was sent. This document is not a security certification, legal opinion, or guarantee of SmartC Studio behavior.

**Attribution:** Sovereign Stack Initiative — Kim Stock. Public project documentation.
