# drainer-alert-reviews

Human reviews of Ethereum contracts that a static wallet-drainer detector flags, with a verdict for each: `excepted` (the alert can be lifted) or `not_excepted` (the alert stands, and the review says why).

A static detector reads a contract's bytecode and flags drainer capabilities, for example:
- it can move tokens a third party approved (`third_party_asset_pull`);
- it takes ETH and gives the payer nothing back on chain (`paid_action_without_return`).

Legitimate contracts have these capabilities too: approval proxies, NFT marketplace conduits, smart-account implementations. This list reviews the most-alerted of them, one by one, with public evidence.

## The rule for `excepted`
A contract is excepted only when every flagged transfer needs something the asset owner did on chain:
- a signature checked on chain;
- being the transaction signer or the caller;
- state the owner set.

Trust in a known operator is not enough. A contract whose privileged callers a third party can change is excepted only while that state is the reviewed one (`pinned_calls`). No public evidence (verified source, project repositories, documentation) means no exception.

## Format
`reviews.json`: `{"schema": 1, "chain_id": 1, "reviews": [...]}`. Each review has these fields:
- `address`, `chain_id`.
- `runtime_sha256` (SHA-256 of the runtime code) and `codehash` (keccak-256, as `EXTCODEHASH`), both read at `reviewed_at_block`. A review applies only to this exact code.
- `verdict`: `excepted` or `not_excepted`.
- `rules`: the detector rules the review covers.
- `pinned_calls`: `[{"to", "data", "returns", "meaning"}]`, the `eth_call` results the verdict depends on. A different return voids the review.
- `reason`, `evidence` (public URLs), `reviewed` (date), `reviewer`.

A consumer should apply an `excepted` review only when all three conditions hold:
1. the code hash matches;
2. the flagged code is the contract's own (not a proxy implementation, which can change under the same proxy code);
3. every pinned call returns what was reviewed.

Each review describes the contract at `reviewed_at_block`. It is not an audit and not a guarantee.

## License
- Non-commercial use: [CC BY-NC 4.0](LICENSE).
- Commercial use needs a paid license: see [COMMERCIAL.md](COMMERCIAL.md).

Licensor: mab.xyz.
