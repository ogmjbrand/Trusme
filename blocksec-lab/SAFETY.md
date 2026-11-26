# Safety and legal rules

These rules apply to every person and every AI assistant working in this lab.

## Allowed
- Code and systems I own.
- Local simulations: Foundry `anvil` (Ethereum) and Bitcoin `regtest`.
- Targets explicitly listed as in scope by a bounty programme, under that programme's rules.

## Never
- Never steal or move funds that are not mine.
- Never store, request or handle real private keys or seed phrases in this repository.
- Never deploy exploit contracts against real users or public networks (mainnet or public testnets with other people's funds).
- Never run destructive or high-volume tests against production systems.
- Never bypass a programme's rules or out-of-scope list.
- Never submit a report automatically. Every report is reviewed and submitted by me, by hand.
- Never send transactions I have not personally approved.

## Evidence labels
- `SUSPECTED` - a tool or the AI flagged it. Not proven.
- `CONFIRMED` - a local, reproducible test demonstrates the issue.
- `FALSE POSITIVE` - investigated and shown to be safe.

A finding may only be called CONFIRMED when the proof-of-concept test is saved in the repo and passes.
