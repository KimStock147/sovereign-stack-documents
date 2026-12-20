# Sovereign Stack Repository Security Review — Version 1.1

**Review date:** 20 December 2026  
**Prepared for:** Sovereign Stack Initiative  
**Project steward:** Kim Stock  
**Status:** Supplemental security review; not a security certification  
**License:** Public Domain, with attribution to Kim Stock and the Sovereign Stack Initiative

---

## 1. Purpose and relationship to the earlier review

Version 1.0 recorded a targeted credential-exposure and secret-hygiene review of the eight public Sovereign Stack repositories accessible at the time. That review found **no confirmed live credentials in the inspected material**, while documenting important limitations: GitHub does not reveal existing secret values; repository and Actions secret names and values were not accessible through the connected review tools; four DOCX documents were not inspected for embedded content; and the work was not an exhaustive scan of every historical object, branch, release artifact, fork, or external copy.

After that review, the public repository `KimStock147/sovereign-stack-ai` was identified and received a separate application-security hardening review. This Version 1.1 records that additional repository and the corrective work merged into its `main` branch.

**Version 1.1 does not change the historical scope of the original eight-repository review.** The accurate scope is:

- **Original credential/secret-hygiene review:** 8 of 8 repositories in the original review set inspected.
- **Supplemental application-security review:** `sovereign-stack-ai` reviewed separately.
- **Current combined repository set discussed here:** 9 public repositories, with the supplemental repository clearly distinguished from the original eight.
- **Private repository:** `Signum-wall` was not included in the original public-repository scan and was left untouched.

This document is separate from `SOVEREIGN_STACK_IMPLEMENTATION_AUDIT_v1.0.md`, which reviews architecture and implementation maturity across the wider project. The two reviews address related but different questions.

---

## 2. Original eight-repository credential review — retained result

The original review inspected targeted source files, documentation, configuration files, environment examples, and accessible commit changes across these repositories:

1. `sovereign-stack-blueprint`
2. `sovereign-stack-documents`
3. `sovereign-stack-initiative`
4. `signums-sovereign-stack-initiative`
5. `sovereign-stack-protocol`
6. `sovereign-stack-governance-sst`
7. `sovereign-stack-governance-ai`
8. `sovereign-stack-capabilities`

The review searched for common exposed credential formats and suspicious credential assignments, including private-key blocks, GitHub token patterns, AWS access-key patterns, Slack tokens, Google API keys, credential-bearing URLs, and assignments involving passwords, passphrases, API keys, access tokens, client secrets, mnemonics, and private keys.

The review also checked accessible default-branch commit records and two retained development branches. No confirmed live credential was identified in the inspected material.

### Important qualification

The result means **no confirmed exposed credential was found in the material actually inspected**. It does not prove that no credential exists anywhere in the account, repository history, private repositories, uninspected documents, GitHub secret stores, releases, forks, backups, or external copies.

The environment examples contained instructional placeholders, including a sample SST treasury passphrase value. Those placeholders were not live credentials. No actual `.env` file was found in the default-branch trees examined; the files located were environment templates such as `.env.example`.

GitHub does not disclose the existing value of a stored Actions or repository secret. The connected review tools could not enumerate those secret names or values. No secrets were rotated, deleted, or changed as part of the review.

---

## 3. Supplemental review — sovereign-stack-ai

**Repository:** [KimStock147/sovereign-stack-ai](https://github.com/KimStock147/sovereign-stack-ai)  
**Security-hardening pull request:** [PR #1 — Harden AI node governance and Red Alert controls](https://github.com/KimStock147/sovereign-stack-ai/pull/1)  
**Merge commit:** `8ac4a489d050aed2b79eae57ed36c0802a20a1c8`  
**Branch:** `security-hardening-v1`  
**Result:** Merged into `main`; merge status was verified.

The supplemental review identified four areas requiring correction.

### Finding A — Request-supplied identity and participant authority

**Original risk:** Governance requests could carry participant identity/account details, and some code paths used a hardcoded human participant type. Client-supplied identity labels are not proof that a caller is a human or is authorized to act for an account.

**Correction merged:**
- Added `src/security.ts` with local operator-token authentication.
- The server now obtains participant ID and Signum account metadata from node configuration rather than trusting identity fields in the request.
- The governance endpoint requires a bearer token.
- Request body size and natural-language input length are bounded.
- Wildcard CORS was removed.

**Remaining limitation:** This is a local operator access control, not decentralized or cryptographic proof of human identity. The configured participant ID and Signum account ID are labels supplied by the node operator. A proper Nostr-to-Signum proof-of-control and verified human identity process remains future work.

### Finding B — Model-controlled confirmation and unsafe governance actions

**Original risk:** The intent parser could influence whether an action was marked as requiring confirmation, and the execution path could accept a caller-supplied `confirmed: true`. A model response or request field must never authorize a protected action.

**Correction merged:**
- The execution layer no longer treats model-provided confirmation flags as authorization.
- Only the read-only `EXPLAIN` and `CHECK_HEALTH` governance actions are enabled.
- State-changing governance actions return `not_implemented` and remain disabled, even if the request says `confirmed: true`.
- The system prompt now explicitly describes itself as guidance, not a security boundary, and documents unavailable operations.

**Remaining limitation:** A secure human-confirmation workflow has not yet been implemented. Before state-changing actions are enabled, confirmation must be authenticated and bound to the exact action, parameters, principal, network, and a fresh nonce, with replay protection and durable audit evidence.

### Finding C — Red Alert process signaling

**Original risk:** The previous design attempted to register a handler for `SIGSTOP`, which cannot be caught or handled. Suspending the Node.js API process itself would also stop the API that may be needed to coordinate recovery.

**Correction merged:**
- The Node.js process now handles catchable `SIGUSR1` and `SIGUSR2` control signals.
- Those handlers stop and resume the llama.cpp child process using `SIGSTOP` and `SIGCONT`.
- The API process remains running while inference is suspended.
- The implementation checks the child process exit state before signaling it.

**Remaining limitation:** Suspending a process stops its execution but does not guarantee that its resident memory is freed. A production resource guard still needs a privileged, independently supervised mechanism such as appropriately configured service controls or cgroups, plus testing on the target hardware. This repository's local behavior is not proof of a complete distributed emergency-control system.

### Finding D — Intent parser advertised actions not implemented by the executor

**Original risk:** The parser could identify actions that the execution layer did not safely or fully implement. Advertising an action is not evidence that the system can perform it correctly.

**Correction merged:**
- The executor now allows only the implemented read-only actions.
- Unsupported or state-changing actions fail closed as `not_implemented`.
- Health reporting no longer implies that SST minting or network registration is available when those integrations are not implemented.
- Startup and status messages were revised to avoid claiming on-chain registration or on-chain reputation that the code does not provide.

**Remaining limitation:** Contribution submission, capability registration, disputes, staking, SST minting, and binding governance operations remain unavailable or unintegrated in this local AI-node prototype.

---

## 4. Verification and test evidence

The hardening pull request added:

- Local operator authentication tests.
- Tests that reject missing or incorrect bearer tokens.
- Tests that verify identity is taken from server configuration rather than request fields.
- A test confirming that a state-changing governance action remains disabled even when the model/request claims it is confirmed.
- A GitHub Actions workflow to build and run the security tests.

The initial CI run exposed an unavailable SignumJS dependency version. The dependency versions were corrected to published `3.3.7` releases, and the subsequent GitHub Actions run succeeded.

**Recorded result:** TypeScript build passed and all five security tests passed in CI before merge.

This is useful verification of the repository's current build and the added tests. It is not a penetration test, external security audit, identity-system certification, or proof that every runtime deployment is configured safely.

---

## 5. Current security posture and open work

The merged changes materially improve the local AI-node prototype, but do not make it production-ready.

| Area | Current status |
|---|---|
| Local governance API bearer authentication | Implemented |
| Server-configured participant/account metadata | Implemented |
| Cryptographic human identity verification | Not implemented |
| Nostr-to-Signum identity binding | Not implemented |
| Human-confirmation challenge for protected actions | Not implemented |
| State-changing governance actions | Disabled; fail closed |
| Read-only explain and health actions | Enabled |
| Red Alert child-process stop/resume | Implemented locally; hardware/resource behavior still needs testing |
| Independent privileged resource supervisor | Not implemented |
| SST minting and on-chain rewards in this AI node | Not integrated |
| Production deployment and penetration testing | Not verified |

### Required next steps before enabling protected actions

1. Implement cryptographic participant authentication and verifiable Nostr/Signum account binding.
2. Establish trusted human-verification and revocation procedures.
3. Implement a one-time confirmation challenge tied to the exact operation, parameters, authenticated principal, network, expiry, and nonce.
4. Prevent replay and duplicate execution; persist authorization and execution evidence.
5. Independently classify protected operations in the executor. Never rely on model intent classification to decide whether authorization is required.
6. Keep state-changing governance actions disabled until the above controls are tested.
7. Test Red Alert behavior on the actual supported hardware, including recovery after child-process failure and host restart.
8. Keep the local API bound to loopback unless a separately reviewed network access-control design is implemented.

---

## 6. Overall conclusion

The original eight-repository credential review remains valid within its stated scope: no confirmed live credential was found in the inspected material, subject to the limitations documented above.

The additional `sovereign-stack-ai` review identified application-level security weaknesses that were addressed in a separate pull request and merged into `main`. The resulting local safeguards are meaningful improvements: request identity is no longer treated as authoritative, unsafe governance writes are disabled, model-generated confirmation is not accepted as authorization, Red Alert signaling targets the inference child rather than suspending the API, and unsupported actions fail closed.

The most important remaining distinction is this:

**Local operator authentication is not decentralized human identity, and a disabled action is not an implemented authorization system.**

The Sovereign Stack should preserve that distinction in its code, documentation, and public claims. No protected governance or economic operation should be enabled until its identity, authorization, confirmation, persistence, and verification requirements are independently enforced and tested.

---

## 7. Change record

| Version | Scope | Result |
|---|---|---|
| 1.0 | Targeted credential/secret-hygiene review of the original eight public repositories | No confirmed live credential found in inspected material; limitations recorded |
| 1.1 | Adds separate application-security review of `sovereign-stack-ai` and records merged hardening PR #1 | Local safeguards implemented; identity and secure confirmation remain open |

---

*Prepared as a supplemental engineering security review for the Sovereign Stack Initiative.*  
*Public Domain · Attribution to Kim Stock and the Sovereign Stack Initiative*  
*Live long and communicate freely. 🖖*
