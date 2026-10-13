> **Stood down, 13 October 2026.**
>
> Lodestar is offline, and so is everything else I was running for The Graph.
>
> I answered 55 support issues, wrote over 50 forum posts, built and tested over 100 open repos, and helped subgraph devs, indexers and Lodestar users nearly every day. Alone, and unpaid.
>
> Every ask for funding, from a tiny grant ([GIP-0090](https://forum.thegraph.com/t/gip-0090-community-allocation-of-0-1-of-issuance-to-the-nights-watch/7083/2)) to part-time work for the Foundation, was met with hostility. I cant keep going without funding.
>
> To follow my work: [nuthatch-indexer.com](https://nuthatch-indexer.com/)

---

# Graph Staking nest

An installable Nuthatch nest for the Graph Protocol's HorizonStaking delegation activity on Arbitrum One.
It is the standalone package intended to serve Lodestar's Delegation Activity feed.

```sh
nuthatch init --from https://github.com/nuthatch-org/graph-staking-nest
nuthatch dev --dir graph-staking-nest --rpc https://your-archive-rpc
```

## Query surface

`delegation_events` is the compatibility view for the Graph Network subgraph's delegation activity
feed. It gives one normalised event stream with `delegation`, `undelegation`, and `withdrawal` types.
`delegation_activity_daily` and `indexer_delegation_activity` are the aggregate views intended for
operator dashboards.

The raw `staking__*` tables remain the ground truth. The view maps only the four declared events;
it does not claim current delegated balances, which require a broader staking-state fold.

## Provenance and release gate

The contract is HorizonStaking at `0x00669A4CF01450B64E8A2A20E9b1FCB71E61eF03`, from block
`42,449,585`. Its ABI is vendored. Archive-backed fixed-range fixtures are committed under
`checks/expected/`. The remaining release work is an independent comparison with the source
subgraph, followed by an explicit Lodestar cutover.
