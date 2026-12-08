# Reusable Digital ID and Digital Assets Subgroup

of OpenID Australian Digital Trust Community Group

**Reusable digital ID and digital assets.**

## Changes

| Assignee | Title | Date | Status |
|----|----|----|----|
| Victoria Richardson | Change Document file name | 2026-09-28 | Completed |
| Eugene Zaid | Reframed draft into Sec.1-6 | 2026-09-30 | Completed |
| Victoria Richardson | Accept changes,resolve comments, finalise draft. | 2026-10-15 | Completed |

## Status and changes in this version (8 December 2026)

**Status:** the subgroup agreed this charter on 23 November 2026 as drafted, subject to validating the problem statement with a business that carries the Travel Rule obligation. That validation is still open.

**Corrections made:** (1) Context: businesses can apply to join the government Digital ID system from 1 December 2026, and businesses using myID are charged from 1 January 2027 at the latest; the out-of-scope line is aligned. (2) Working arrangements: meeting time and dates, review moved to 15 February 2027, chair confirmed, ADTCG endorsement recorded. (3) Deliverables: the landscape map is built from a journey; the month 3 row carries the review date. (4) "DRAFT" removed from the Problem Statement heading.

**For decision on 21 December, marked and not made:** (1) the co-chair line in section 5; (2) a guardrail on problem before candidates and on separating compliance requirements from business needs; (3) whether section 2 should be narrowed after the 7 December walk-through, which placed the gap between providers and not inside any one of them. Section 2 is unchanged in this version.

# Problem Statement

## 1. Context

Australia now has legislated frameworks for both digital identity and digital asset platforms.

- <mark>Businesses have been able to apply to join the government Digital ID system since 1 December 2026. Businesses that use myID will contribute to its costs from 1 January 2027 at the latest.</mark>
- The digital assets licensing regime starts on 9 April 2027, and the reformed AML/CTF regime has applied to virtual asset services since 31 March 2026.

Alongside the government system, private sector identity verification services (including those built on the Attorney-General’s Department ID Match services, and bank-backed schemes such as ConnectID) already verify identity at scale and are where much of the reuse will happen first.

Identity, credentials and digital assets are being regulated and built in parallel silos: federal Digital ID, state wallets and mDLs, the Consumer Data Right, the new digital asset platform regime, and the reformed AML/CTF regime for virtual asset service providers. Each is sound on its own terms. Together they leave people re-proving themselves, and leave a tokenised economy that cannot reliably link an asset to a verified holder.

## 2. Initial Focus: the credential to on-chain claim binding under the AUSTRAC Travel Rule

The initial focus will be the reformed [AML/CTF reporting obligations](https://www.austrac.gov.au/new-austrac/designated-services-newly-regulated-entities/virtual-asset-designated-services) for Virtual Assets Service Providers (VASPs) under the updated [Travel Rule](https://www.austrac.gov.au/industry-and-business/obligations-and-guidance/additional-guidance/travel-rule/travel-rule-overview). In AUSTRAC's terms: if you accept an instruction to transfer value, you will have obligations. These depend on the type of transfer and in some cases include collecting and verifying information about the payer and collecting the payee's full name.

Meeting these obligations increasingly depends on verified identity being reusable at the point of an on-chain asset transfer. Identity is verified off-chain (AGDIS accredited providers, private verification services, ConnectID, bank KYC) and held as a verifiable credential or scheme assertion. On-chain participation is controlled separately by claims registries and permissioned token standards ([ERC 3643 and ERC 734/735 ONCHAINID](https://www.erc3643.org/), attestation layers such as the [Ethereum Attestation Service)](https://docs.attest.org/docs/welcome) that hold a claim about an address, not a person.

The two are joined by a binding: this address is controlled by a subject verified by this issuer under this scheme at this time. Existing standards create that binding. None gives it a standard lifecycle, and the Travel Rule obligation lives across the whole lifecycle:

1. Creation: how a credential becomes, or authorises, an on-chain claim without personal data on-chain.
2. Persistence: what the binding means after credential rotation, re-issue, key or address change, or issuer change.
3. Revocation and re-verification: how an off-chain status change (credential revoked, KYC lapsed, sanctions hit) reaches the on-chain claim and the relying VASP in time to act.
4. Cross-registry trust: how a VASP relying on one registry decides whether to trust a claim anchored in another, and which issuers stand behind it.

## 3. The “Exam Question”

Which stages of that lifecycle can be standardised by extending existing OIDF specifications or through a new OIDF profile, and which belong elsewhere?

## 4. Scope

In scope: validate the problem with VASPs, identity providers and registry operators; map existing bridging approaches (including mapping members have already done) to the four stages; map OIDF instruments to the stages; identify gaps; draft one contribution to the relevant OIDF working group; one factual liaison note to AUSTRAC and Treasury.

Out of scope: changes to on-chain standards or endorsement of any registry or vendor; Travel Rule messaging between VASPs (IVMS 101) except where the binding touches it; legal or regulatory advice; the charging arrangements for businesses that use myID, which apply from 1 January 2027 at the latest (noted as a constraint, not solved here); a ratified standard, regulator endorsement or production adoption within the subgroup's life.

## 5. Deliverables and working arrangements

| By | Output |
|----|----|
| Month 1 (Nov 2026) | Charter agreed (23 November 2026); members and roles; landscape map, built from a simple journey that states the problem step by step, not from a list of specifications (decision of 23 November) |
| Review (15 Feb 2027) | Three or four reference scenarios with gap analysis by stage; review: continue, re-scope or close |
| Month 6 (Apr 2027) | One draft contribution to an OIDF working group; liaison note sent; optional member interoperability demonstration |

- Fortnightly meeting on Mondays, 5:00pm to 6:00pm Sydney time, pre-read distributed 48 hours ahead. Dates to the review: 21 December 2026; no meeting on 4 January 2027; 18 January, 1 February and 15 February 2027.
- Six months from the first meeting (23 November 2026), with the review on 15 February 2027.
- Chair: Eugene Zaid, in a personal capacity.
- Co-chair: nominations sought from a VASP or Travel Rule solution provider so the obligation holder is in the room.
  - For decision on 21 December 2026: one nomination has been received; whether it meets the line above is for the group to decide on 21 December. The group decides whether to change the line above or keep a seat for a business that carries the obligation.
- Members: OIDF members, identity providers and scheme operators, VASPs, registry or attestation operators, banks; AUSTRAC and Treasury invited as observers.
- Consensus is recorded; disagreements are recorded with positions.

ADTCG endorsed the subgroup on this charter on 19 October 2026. The review on 15 February 2027 is the point at which ADTCG decides whether the work continues.

## 6. Future Focus

Once the Travel Rule binding is mapped, the same lifecycle applies to tokenised deposits, tokenised securities and permissioned DeFi, and to the wider reusable identity questions set out in Appendix B (fragmented rails, standards baseline, liability and commercial model, inclusion). The subgroup will recommend at the month-three review which of these it takes on and which belong with other ADTCG subgroups (inclusion in particular) or with OIDF working groups directly.

# Appendix A. Notes for contributors

## Guardrails

- Vendor neutral: implementations are evidence, not candidates.
- Public sources and member-contributed material only; no confidential commercial information.
- No personal data on-chain is a constraint on every option, not an option.
- Consensus lands in this document; bilateral conversations feed it.
- Generated text is labelled as such until a member has reviewed and adopted it.
- Australian anchor first (AML/CTF reforms, AGDIS, private verification services, ConnectID); international alignment second (FATF guidance, other OIDF community groups).
- Proposed on 7 December 2026, for confirmation on 21 December: agree the problem before any candidate is discussed, and keep what the regulation requires apart from what a business needs for its own reasons.

## Fixed constraints

AML/CTF obligations and the Travel Rule as legislated; existing on-chain standards and their governance; the Digital ID Act and AGDIS accreditation and <mark>charging rules</mark> as they stand.

## Candidate OIDF instruments by stage

The table below is the starting list from October 2026 and is untested. The working version, step by step, is in the Travel Rule journeys document. "Belongs outside OpenID" is an acceptable answer for any stage.

| Stage | Instrument | Why |
|----|----|----|
| Creation | OpenID for Verifiable Credential Issuance and Presentation | Credential to claim without personal data on-chain |
| Persistence | OpenID Federation (entity statements, trust marks) | Binding survives key, address and issuer change through discoverable trust chains |
| Revocation and re-verification | Shared Signals Framework, CAEP | Off-chain status events reach relying parties |
| Cross-registry trust | OpenID Federation; OpenID Connect for Identity Assurance | Issuer discovery and assurance metadata a Travel Rule record needs |

## Questions for contributors

- Is the Travel Rule the right anchor obligation, or the entry point to a wider binding problem (tokenised deposits, tokenised securities, permissioned DeFi)?
- Which stage do members feel most acutely today: revocation reach or cross-registry trust?
- Who among us operates, or relies on, a registry or attestation layer in production?
- Does anyone already hold a mapping of OIDF instruments to on-chain claims we should start from?
