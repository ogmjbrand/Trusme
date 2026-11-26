# BlockSec Lab

A personal, ethical blockchain security research workspace (Ethereum + Bitcoin).
It lives inside the Trusme repository but is completely separate from the TrustOS app.

## Folder map

| Folder | What goes in it |
|---|---|
| `ethereum/targets/` | Copies of smart-contract code you are authorised to study |
| `ethereum/findings-raw/` | Raw output from scanners (Slither, Aderyn...). Unverified. |
| `bitcoin/notes/` | Notes on Bitcoin Core, Script, wallet and Lightning research |
| `findings/` | One file per finding, each marked SUSPECTED, CONFIRMED or FALSE POSITIVE |
| `reports/` | Draft bug-bounty reports (never auto-submitted) |
| `programs/` | Notes on each bounty programme: scope, rules, rewards |
| `docs/lessons/` | Plain-language lessons learned while building the lab |

## The golden rule

A tool raises a suspicion. The AI explains it. Only a test you can run proves it.

Read [SAFETY.md](SAFETY.md) before doing any research.

## Build stages

1. Research workspace and GitHub setup  <- current
2. Ethereum static analysis
3. Ethereum testing and proof-of-concept generation
4. Bitcoin source-code research
5. AI analysis and vulnerability verification
6. Bug bounty report generator
7. Research dashboard and finding tracker
8. End-to-end testing and documentation
