# getVoteAccounts

Returns validator vote accounts divided into current and delinquent sets.

## Parameters

The optional configuration selects commitment, filters to one vote-account pubkey, controls whether unstaked delinquent accounts are retained, and changes the delinquent slot distance. The default delinquent distance is 128 slots.

## Result

The result contains `current` and `delinquent` arrays. Each entry reports the vote and node pubkeys, active stake, commission, current-epoch membership, up to five recent epoch-credit tuples, last voted slot, and root slot. `inflationRewardsCommissionBps` is optional for compatibility with nodes that predate basis-point commission reporting.

Each epoch-credit tuple is `[epoch, credits, previousCredits]`. The order of entries within each array is unspecified.

## Semantics

All values are read from one bank, the reference bank, selected by `commitment`. The reference slot is that bank's slot.

### Which accounts are considered

The candidate set is every vote account in the reference bank: every account owned by the Vote program that holds lamports and contains an initialized vote state. Membership in the candidate set does not depend on stake and does not depend on whether the account was admitted to the voting set for the current epoch. Under Alpenglow in particular, a vote account that did not qualify for a Validator Admission Ticket (SIMD-0357) is still a candidate.

If `votePubkey` is given, the candidate set is reduced to that one account. A `votePubkey` that is valid base58 but names no candidate yields two empty arrays, not an error.

### Current or delinquent

With `d` the delinquent slot distance, a candidate is current when its `lastVote` is greater than `referenceSlot - d`, and delinquent otherwise. When the reference slot is less than `d`, a candidate is current when its `lastVote` is greater than zero.

Stake plays no part in this test: an account with no active stake that voted within the distance is current.

### Which accounts are returned

Every current candidate is returned in `current`.

A delinquent candidate is returned in `delinquent` when its `activatedStake` is greater than zero. A delinquent candidate with no active stake is returned only when `keepUnstakedDelinquents` is true.

No other condition removes an account from the result. An implementation MUST NOT omit an account because it is absent from the current epoch's voting set; that fact is reported in `epochVoteAccount`.

### Field values

- `activatedStake` is the sum, in lamports, of the effective stake at the reference bank's epoch of every stake delegation to the vote account. It is reported for every returned account, whether or not the account is in the current epoch's voting set.
- `epochVoteAccount` is true when the account is in the voting set fixed for the reference bank's epoch: the set used for consensus and the leader schedule in that epoch. Under Alpenglow this is the set of accounts admitted by the Validator Admission Ticket rules at the previous epoch boundary. A client that wants only admitted validators filters on this field.
- `lastVote` is the most recent slot the vote state records a vote for, or 0 when it records none.
- `rootSlot` is the vote state's root slot, or 0 when it has none.
- `epochCredits` holds the most recent five entries of the vote state's epoch-credit history, oldest first.

## Implementation notes

- [**Agave**](../../implementations/agave.md): reference implementation. See the pinned [request handler](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc.rs#L3011-L3018) and [processor](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc.rs#L1160-L1251). The candidate set is the bank's stakes cache (`Bank::vote_accounts`); `epochVoteAccount` is membership in `Bank::epoch_vote_accounts` for the bank's epoch, which is filtered by the admission rules at the epoch boundary.
- [**Cloudbreak**](../../implementations/cloudbreak.md) requires both Vote and Stake programs in its index. It returns -32602 when the method is disabled and NodeUnhealthy (-32005) while the first stake snapshot is not ready. It accepts but ignores `commitment` and always derives the reference slot from finalized indexed state.
- An implementation that keeps only the current epoch's voting set in memory has to derive the candidate set and `activatedStake` from the Vote and Stake program accounts. Effective stake at a given epoch changes only at the epoch boundary and while that epoch's staking rewards are being credited, so the derived table can be cached between those points.
