---
number: 0065
title: Define which vote accounts getVoteAccounts returns
authors: [bartenbach]
status: draft
created: 2026-11-28
reference-implementations: [https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc.rs#L1160-L1251, https://github.com/bartenbach/firedancer/blob/7620f9a6887d66d3a12849f34cd4c29719f58d8c/src/discof/rpc/fd_rpc_tile.c#L8693-L8911]
---

# Define which vote accounts getVoteAccounts returns

## Summary

`getVoteAccounts` says how an account is sorted into `current` or `delinquent`, but not which vote accounts are considered in the first place. This proposal defines that: every vote account in the bank is a candidate, whether or not it is in the current epoch's voting set, and `epochVoteAccount` reports membership in that set. It also writes down the current/delinquent test, the unstaked-delinquent rule and the meaning of each field exactly.

## Motivation

Since Alpenglow, the set of validators that vote in an epoch is no longer "every vote account with stake". A vote account has to hold a BLS key, active stake and enough lamports for the Validator Admission Ticket (SIMD-0357), and the set is capped at 2,000 accounts. So there are now two sets a server could reasonably answer from, and the spec does not say which:

- Agave answers from the bank's full vote-account table and marks the admitted ones with `epochVoteAccount`.
- A server that keeps only the epoch's voting set in memory answers from that, and accounts outside it vanish from the result.

The two answers differ in ways clients can see. On mainnet-beta at epoch 1099 (2026-11-28), Agave with `keepUnstakedDelinquents: true` returned 6,814 vote accounts:

| | accounts |
|---|---|
| current, in the voting set | 655 |
| delinquent, in the voting set | 4 |
| delinquent, holding active stake, not in the voting set | 8 (84,294 SOL delegated) |
| delinquent, no active stake, not in the voting set | 6,147 |

The third row is the one that matters. Those eight accounts hold other people's stake and are earning nothing. A delegator, a stake pool or an explorer finds them today by looking in `delinquent`. Answering from the voting set alone removes exactly the accounts a staker most needs to see, and it does so silently: the stake does not show up as delinquent, it does not show up at all.

The same applies to tooling. `solana validators`, watchtower's delinquency check and block explorers all read this method and treat a missing account as "does not exist", not as "not admitted this epoch". A validator that runs short of lamports for its ticket would disappear from every one of them instead of showing as delinquent.

There is no loss in the other direction. A client that wants only the voting set already has `epochVoteAccount` and can filter on it.

## Specification

The normative text is the new `Semantics` section of `methods/http/getVoteAccounts.md`. In short:

1. **Candidates.** Every account owned by the Vote program that holds lamports and contains an initialized vote state, read from the bank selected by `commitment`. Stake and voting-set membership do not affect candidacy. `votePubkey` narrows the candidates to one account; a pubkey that names no candidate gives two empty arrays.
2. **Current or delinquent.** Current when `lastVote > referenceSlot - delinquentSlotDistance`; when the reference slot is below the distance, current when `lastVote > 0`. Stake plays no part.
3. **Returned.** Every current candidate. A delinquent candidate when `activatedStake > 0`, or always when `keepUnstakedDelinquents` is true. Nothing else removes an account, and an implementation MUST NOT drop an account for being outside the epoch's voting set.
4. **Fields.** `activatedStake` is the effective stake delegated to the account at the bank's epoch, for every returned account. `epochVoteAccount` is membership in the voting set fixed for the bank's epoch (under Alpenglow, the admitted set). `lastVote` and `rootSlot` are 0 when the vote state has none. `epochCredits` is the last five entries, oldest first. Array order is unspecified.

The YAML gains field descriptions and one example of a staked account outside the voting set. No type changes.

### Alternative considered: return only the voting set

This is simpler to serve and arguably matches the method's name under Alpenglow. It was not chosen because it hides delegated stake (above), because it changes the meaning of an absent account for every existing client, and because it makes `epochVoteAccount` always true and therefore useless. If a cheap "voting set only" answer is wanted, it is better added later as an explicit option than made the default by omission.

## Return-type impact

None. No field is added, removed or retyped. `epochVoteAccount` and `activatedStake` gain a precise definition.

## Compatibility

- **Agave** conforms. This proposal describes its behaviour at the pinned revision and at v4.4.2.
- **Firedancer** at upstream answers from the epoch's voting set and would need to derive the candidate set and delegated stake from the Vote and Stake program accounts. The linked branch does that: one walk of the accounts builds a table of vote accounts and effective stake, which is reused until the epoch changes, a Vote program transaction lands, or (while the epoch's staking rewards are still being credited) 30 seconds pass. On a test cluster it returns the same accounts and values as Agave for the default call, `votePubkey`, `keepUnstakedDelinquents` and a custom `delinquentSlotDistance`.
- **Cloudbreak** derives its answer from indexed Vote and Stake accounts and is expected to conform on candidacy; its existing deviations (commitment ignored, product-local errors) are unchanged.
- **Superbank** does not serve the method.

For clients the change is not breaking: responses from conforming servers do not change. Clients of a server that returned only the voting set will start seeing the accounts outside it, marked `epochVoteAccount: false`.

## Reference implementation

- Agave: [processor](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc.rs#L1160-L1251). Candidates come from `Bank::vote_accounts` (the stakes cache); `epochVoteAccount` from `Bank::epoch_vote_accounts`, which is filtered by the admission rules at the epoch boundary.
- Firedancer RPC tile, branch `rpc-agave-compat-v2`: [stake table and handler](https://github.com/bartenbach/firedancer/blob/7620f9a6887d66d3a12849f34cd4c29719f58d8c/src/discof/rpc/fd_rpc_tile.c#L8693-L8911).

## Security considerations

An unfiltered request with `keepUnstakedDelinquents: true` returns every vote account on the cluster, several thousand entries on mainnet-beta; the default request is bounded by the number of accounts that are voting or hold stake. Implementations that derive stake by walking Stake program accounts should cache the result as described above and not rebuild it per request, and should apply their usual response-size and rate limits. No new data is exposed: every value is already readable from the accounts themselves.
