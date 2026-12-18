# HIVE-016 — Optional faucet address-prefill metadata

## Proposal type
Add optional column: addressPrefillParameter (string or null).

## Affected scope
Faucet listings and schema; pilot only on Algorand TestNet. Update faucet wiki and column metadata if approved. No new requirement imposed on other providers.

## Motivation
The canonical algorand-foundation-testnet-dispenser offer has a Faucet action button but no machine-readable description of its documented account query parameter. A developer who already has a testnet account must enter it again. The provider explicitly supports pre-populating the address via ?account=YOUR_ALGORAND_ADDRESS.

## Evidence
- Provider README: https://github.com/algorandfoundation/testnet-dispenser/blob/0fbb772732f113e2142bb1c0b7864b00a2e35ec4/README.md
- Provider implementation: https://github.com/algorandfoundation/testnet-dispenser/blob/0fbb772732f113e2142bb1c0b7864b00a2e35ec4/src/components/DispenserForm.tsx
- The useEffect reads URLSearchParams(window.location.search).get("account"), then sets and validates the address. Submission is separate and requires valid address plus CAPTCHA.
- Current listing: https://github.com/Chain-Love/chain-love/blob/main/listings/specific-networks/algorand/faucets.csv
- Current canonical offers: https://github.com/Chain-Love/chain-love/blob/main/references/offers/faucets.csv
- Current faucet schema (json-tools) blob b0a288af2b726d509cf44329e2517bb7397129fc has no dedicated prefill field.

## Proposed behavior
An optional network-specific listing value addressPrefillParameter=account, initially only for the verified Algorand TestNet dispenser. Null means not documented, not necessarily unsupported. Keep the existing verified HTTPS Faucet button URL unchanged. A client may offer an explicit user-initiated action to open that same URL with an address supplied by the user. Construct the link with URL.searchParams.set rather than raw concatenation. Do not automatically transmit a connected wallet address, prefill secrets, bypass CAPTCHA, submit a form, claim tokens, or change the destination origin. No API/transaction capability is implied. Preserve the ordinary unmodified Faucet link. The field may be omitted if maintainers prefer keeping this information in additionalNotes.

## Acceptance criteria
- The resolved faucet record exposes the optional field without changing existing listing behavior.
- The pilot value is documented by the provider and does not assert support for any other faucet.
- Existing records without verified support remain null.
- Client URL construction preserves unrelated parameters and replaces only the documented parameter.
- Prefill does not trigger a claim; provider validation and CAPTCHA remain intact.

## Executed prototype
Node.js v22.16.0, node --test: 7 passed, 0 failed. The provider's effect body was reproduced verbatim with recorded state/validation callbacks, and a small URL construction prototype was tested for populated, absent and blank account, query injection encoding, unrelated parameters, replacement and non-HTTPS rejection. No React browser rendering, live faucet calls, database migration or production integration was run. Four targeted duplicate searches found no matching prefill proposal, but cannot guarantee no overlap. Related address-format proposal #6662 is a different question (which address formats are accepted).

## Reward and authorship
Request consideration under https://github.com/Chain-Love/chain-love/discussions/41 for the 10 USDC approved-DBIP reward. Approval and payment are discretionary; no payment claimed as earned. Public Ethereum receiving address can be supplied separately. AI assisted with research, prototype tests and drafting; account owner personal verification not represented as completed.
