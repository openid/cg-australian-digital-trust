# Travel Rule Journeys

<mark>DRAFT v0.6. 07/12/26. Prepared by Eugene Zaid in a personal capacity from AUSTRAC's public guidance. Journey 1 was walked through by the subgroup on 7 Dec 2026; the last column records its first view. Read by one exchange practitioner; no provider that carries the obligation has reviewed it yet.</mark>

**Purpose:** state the problem as a flow, so the group can say for each step whether a building block exists, is missing, or belongs outside OpenID.

**The Travel Rule:** a business that sends/receives value for a customer must collect, verify & pass on information about the payer and the payee to the other business in the transfer. <mark>From 31 March 2029, transfers involving unverified self-hosted wallets are reportable. "Unverified" is not yet defined by AUSTRAC.</mark>

**Terms:** an *address* is a public string on a ledger; anyone can create one and no directory says who is behind it. In a *custodial* wallet a provider holds the keys. In a *self-hosted* wallet the person does. An *alias* is a readable name that resolves to an address. A and B mean Provider A and Provider B. In AUSTRAC's terms: digital assets are *virtual assets*, Alice is the *payer*, Bob is the *payee*, A is the *ordering institution*, B is the *beneficiary institution*, and the message is the *transfer message*.

**Four stages of a link** (for example person to account, provider to address, person to wallet): *creation*, the link is first made; *persistence*, the link is relied on again later; *cross-registry trust*, another organisation relies on a link it did not make; *revocation and re-verification*, the link ends or is checked again, and others learn of it. Verifying a person's identity comes before any link and is marked *precondition*.

**Two kinds of requirement:** what AUSTRAC's guidance asks for (the third column), and what a provider or customer needs for their own reasons, such as not paying the wrong person. The second kind is marked "business need". A fuller split of the two is in progress (action from 7 Dec).

## Journey 1: provider to provider (custodial wallets)

Alice, a customer of Provider A, sends a digital asset to Bob, who joined Provider B earlier. Both providers are licensed or registered. Both wallets are on the same ledger (for different ledgers see variant 4).

| # | What happens | What AUSTRAC's guidance says (our reading) | The open question | Stage | Subgroup's first view, 7 Dec (no provider present) |
|----|----|----|----|----|----|
| 1 | Alice joins Provider A. | A verifies her identity. The Travel Rule pages speak of "reliable and independent data" and point to the customer due diligence guidance. They set no levels of assurance. | What evidence of that check exists afterwards, and in what form? | Precondition | Internal to A. No gap. Matters only if the evidence is later shown to another organisation. |
| 2 | A opens an account for Alice. Her balance is a record in A's own books. The assets sit at addresses A controls. They may be pooled with other customers' assets (an omnibus address) or kept at an address used only for her. | Nothing specific at this step. At step 5, A must pass on information that identifies the assets, such as the address and any tag or memo. | The link is person to account, inside A. What links A itself to the addresses it controls, and who can check that? | Creation | Internal to A and proprietary. No shared standard needed. The group does not know how providers do this today. |
| 3a | Bob gives Alice his address, or an alias that resolves to one: on an invoice, in a message or in person. | Nothing. This happens between Alice and Bob before any provider is instructed. A business need, not a Travel Rule requirement in the guidance we read. | How does Alice know the address is Bob's, is current and was not altered on the way? Payments call this confirmation of payee. | Persistence; cross-registry trust | New step, added 7 Dec. A gap, as a business need. |
| 3b | Alice instructs a transfer. She supplies Bob's name and the address or alias he gave her. | A collects the payee's full name. It need not verify it (unless the payee is also A's customer). | Is this still the same Alice? Nothing ties the address to Bob except her word. Whoever controls an alias can change the address it points to. | Persistence | Not discussed in depth. Chair's view, untested: aliases probably sit outside OpenID. |
| 4 | A works out who controls the <mark>destination wallet address.</mark> | <mark>A decides on reasonable grounds which of four kinds it is:</mark> (1) custodial at a licensed or registered provider; (2) custodial at a provider that need not be; (3) custodial at one that should be but is not; or (4) self-hosted. A must not transfer in the third case. A is not asked to establish who Bob is beyond collecting his name (step 3b); B checks the payee details (step 7). | How is an address resolved to a provider, and how is the provider's status checked? | Cross-registry trust | Open. Raised: a register of licensed or registered providers that others can check; which registers to recognise across borders. |
| 5 | A sends the transfer message to B, usually off the ledger, between the two providers (<mark>before the ledger transfer</mark>). This message, not the ledger, carries the Travel Rule information. | Payer details, the payee's full name and tracing information (addresses, any tag or memo), sent securely. | IVMS 101, an industry data model, covers what the message contains. It does not cover the rest: how do two providers find and authenticate each other? What lets B rely on A's check of Alice? | Cross-registry trust | Gap. No common way for providers to find, authenticate and rely on each other. Proprietary networks fill it. |
| 6 | The asset moves on the ledger, from an address A controls to an address B controls. Nothing at this step checks who anyone is. | The message may be sent ahead of the ledger transfer, but not after it. The guidance does not ask for personal data on the ledger. | None here. A public ledger checks keys, not people. Customers' names never appear on it; at most an address or tag that only the provider can link. | None | Nothing to check. Different ledgers: variant 4. |
| 7 | B matches the incoming transfer and the message to Bob, and credits his account in its own books. B cannot stop the ledger transfer. It can only withhold the credit. | B must hold the payer details, the payee's full name and the tracing information, make sure the payee information is accurate before releasing the transfer, and classify the sending wallet. If information is missing or wrong, B must generally not release the assets. | What does B rely on to say "this deposit is Bob's"? | Persistence | Gap. Raised: verifiable information about payer and payee that travels with the message and can be checked independently of the network that carries it. |
| 8 | Later, something changes: a lapsed verification, a closed account, a provider losing its licence or registration. | A re-verifies its own customer when it doubts what it holds. A checks the receiving provider's status before each transfer. The guidance does not cover telling other providers of a change. | Who learns of the change, and how fast? A settled transfer cannot be undone. | Revocation and re-verification | Open. Raised: organisation identifiers cover providers, not customers; on-chain claims that point to a credential. Not assessed. |

## Journey 2: self-hosted wallets, ending at a provider

Alice and Bob each hold their own keys. Bob later cashes out through Provider B. Redeeming a stablecoin directly with its issuer is not covered in the guidance we read.

| # | What happens | What AUSTRAC's guidance says (our reading) | The open question | Stage |
|----|----|----|----|----|
| 1 | Alice sends the asset to Bob directly, wallet to wallet. | The guidance puts Travel Rule duties on businesses that send or receive for customers. No such business is involved here, so it describes no duty at this step. Other laws still apply. | None for the Travel Rule. The ledger shows two addresses and nothing else. | None |
| 2 | Bob joins Provider B to cash out. | B verifies his identity. | As journey 1, step 1. | Precondition |
| 3 | Bob sends the asset from his own wallet to an address B gives him. This is a new transfer. Bob is both payer and payee. | B decides on reasonable grounds that the sending wallet is self-hosted. B obtains the payer's details and the wallet address, usually from Bob, and follows its own policy on any steps to verify who controls the wallet. If B cannot obtain them, it must reject the transfer. | How does Bob prove he controls that wallet? Is the proof tied to his verified identity? Could another provider reuse it? Practitioner input: handled today by whitelists and delays on new addresses. | Creation; cross-registry trust |
| 4 | B exchanges the asset and pays Bob, for example to his bank account. | The exchange is not a transfer. Paying Bob is a new transfer, and the Travel Rule may apply to it, for example to the bank that sends the money. B's customer due diligence applies throughout. | B knows Bob. It does not know Alice or anyone earlier in the chain. | None |
| 5 | Later, Bob changes wallet or loses control of his keys. | The step 3 duties apply again on each new transfer. The guidance does not say how long a proof of control lasts. | Who learns that the earlier proof no longer stands? Addresses are disposable, so proof must be cheap. | Revocation and re-verification |

## The problem as we understand it today

In journey 1 the customers are never named on the ledger. Two links matter: address to provider (steps 2 and 4) and customer to account inside each provider (steps 2 and 7). The message at step 5 joins them. In journey 2 one link matters: verified person to self-hosted address (step 3).

As far as we can tell from the guidance, each link is made and held inside one provider's records. We have not found a common, portable way to say who made a link, on what evidence, whether it still holds, or who is told when it ends. The subgroup's first view on 7 Dec narrows this: what stays inside one provider (steps 1 and 2) is that provider's own business and needs no shared standard. The gap is where one party relies on another: the address Bob gives Alice (3a), finding and checking the other provider (4), the exchange between providers (5), matching at the receiving end (7) and telling others of a change (8). This remains a hypothesis for a provider to confirm or correct.

**Four variants:** (1) Alice, at Provider A, sends to Bob's self-hosted wallet: there is no Provider B and no message, and A follows its own policy on who controls the address. (2) Alice is a business: journey 1, step 3b has two links to check, the business to the account and the signer to the business. (3) Alice sends from her own wallet straight to Bob's address at Provider B: Alice is the payer, and B must obtain her details, usually from Bob. (4) The two providers use different ledgers: a bridge or an intermediary sits between them, which adds a party to trust and a question of when the transfer is final. Raised on 7 Dec; parked.

## Candidates (untested)

**How to read this:** on 7 Dec the subgroup asked that the problem be agreed before any candidate is discussed.

The table is kept for the 21 Dec session. It is not a recommendation, and "belongs outside OpenID" is an acceptable answer for any step.

| Stage | Journey 1 | Journey 2 | Candidate OpenID work |
|----|----|----|----|
| Precondition | 1 | 2 | OpenID Connect for Identity Assurance. First view for journey 1: internal to a provider; a candidate only where the evidence is shown to another organisation. |
| Creation | 2 | 3 | OpenID for Verifiable Credential Issuance. First view for journey 1: internal to a provider; a candidate only where the evidence is shown to another organisation. |
| Persistence | 3a, 3b, 7 | 3, if the proof is reused | OpenID for Verifiable Presentations; HAIP profile |
| Cross-registry trust | 4, 5 | 3 | OpenID Federation; FAPI 2.0 for the exchange between providers |
| Revocation and re-verification | 8 | 5 | Shared Signals Framework (CAEP, RISC); OpenID Federation for provider status |

Variant 2 (a signer acting for a business): the Authority claims extension to Identity Assurance is a candidate.

**May belong outside OpenID:** the message format (journey 1, step 5; IVMS 101 covers its content); looking up which provider controls an address (journey 1, step 4); aliases (journey 1, step 3b); proof of control of an address (journey 2, step 3); identity of organisations (journey 1, step 4). Added on 7 Dec: confirming an address with its owner before paying (journey 1, step 3a); transfers across ledgers (variant 4).

**Also raised on 7 Dec, not assessed:** identifiers for organisations (LEI and verifiable LEI), which cover providers but not their customers; on-chain claims that reference a credential by its hash (ERC-735 was named); a register of licensed or registered providers that others can check.

**Asked of the group for 21 Dec:** is the first view right for each step; which of steps 3a, 4, 5, 7 and 8 hurts most; and who can check this against a real provider's process?

**Sources:** AUSTRAC Travel Rule guidance pages (overview; ordering institutions; beneficiary institutions; when the travel rule doesn't apply; additional obligations for virtual assets), as read on 23 and 24 Nov 2026; IVMS 101.2023 (intervasp.org). A simplified reading of public guidance; not legal advice and not the position of any organisation. Steps 3b, 4 and 7 of journey 1 were rechecked against the ordering institution and virtual asset pages on 7 Dec 2026.
