# CINNABAR (CNB)

> Cinnabar is red because it was never asked to be stable.

A self-contained proof-of-work ledger where three unrelated primitives must agree before a block agrees: an
elliptic-curve signature, a lattice signature, and a hash-based one-time signature. A single-signature path
does not exist in the code.

| | |
|---|---|
| Supply cap | 10,500,000 |
| Premine | 315,000 (3.00%) |
| Genesis subsidy | 48.500 |
| Halving | every 105,000 blocks (~36.5 days) |
| Target block time | 30s |
| Initial difficulty | 2^17 |
| Transactions per block | 32 |
| WOTS+ leaves per wallet | 8 |
| Keystore | Argon2id (64 MiB) + AES-256-GCM |
| Address | 43 chars, prefix `CNB`, hashes all three public keys |

**Why the locks do not collapse into one.** An address hashes all three public keys at once, so replacing the
algorithm behind any lock never moves the address system and never invalidates history. Balances sit in an
accounts table with nonces, so an old transaction cannot be replayed.

**How it fails.**

| Scenario | Consequence |
|---|---|
| secp256k1 broken | Lock one falls, two remain |
| module-LWE solved | Lock two falls, the hash signature remains |
| Second-preimage resistance broken | The ledger loses its notary. This is the real end |
| Randomness or keystore compromise | Keys from that source die retroactively |

**What this is not.** A local ledger experiment published for reading. Not listed, not for sale, no
fundraising, no investment advice, no claim of return.

**What stays local.** The sealed keystore, the fifty-address key documents and the chain databases are not
published. Full whitepapers in English and Chinese ship with the local project.
