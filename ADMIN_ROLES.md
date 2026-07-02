# Admin Roles & Key Management Disclosure

This document discloses all privileged capabilities in the deployed CRMC contract
(`0x61cA155F1660b0af117Ed00321d1c3EE264ef943`, Polygon), who holds them, and how
keys are managed. It exists to address the centralization finding (CHC-03) in the
CertiK audit transparently.

## Role model

The contract has two privilege levels:

### 1. Owner (single address)

| Capability | Function | Risk if abused |
|---|---|---|
| Pause / unpause all transfers | `pause()` / `unpause()` | Trading halt |
| Grant / revoke supervisor role | `setSupervisor` / `removeSupervisor` | Expands privileged set |
| Transfer ownership | `transferOwnership` | Hand over control |
| All supervisor capabilities | (owner passes `onlySupervisor`) | See below |

The owner **cannot**: mint tokens (no mint function exists), change balances directly,
modify fees (there are none), or upgrade the contract (not a proxy).

### 2. Supervisor (allowlist of addresses)

| Capability | Function | Purpose |
|---|---|---|
| Burn own tokens | `burn` | Supply reduction per tokenomics |
| Burn with allowance | `burnFrom` | Buyback-and-burn operations |
| Freeze / unfreeze a wallet | `setLockedWalletEntity` / `removeLockedWalletEntity` | Compromise / compliance response |
| Create vesting lock | `transferToLockedBalance` | Team / partner vesting |
| Extend a lock slot | `setLockTime` | Vesting adjustments (extend-only within ordering rules) |
| Read any lock schedule | `getLockedUserInfo` | Operational visibility |

## Current key configuration


| Item | Status |
|---|---|
| Owner address | `0x32f33F74436C2E8B7AB765B5ab354f333d49a674` |
| Owner key type | `Gnosis Safe multisig (2-of-3)` |
| Multisig signers | `2 of 3 — CEO / CTO / COO` |
| Timelock | `Not currently deployed. Owner functions are operationally gated by multisig approval. Timelock adoption is on the roadmap for Q4 2026.` |
| Supervisor addresses | `0x584659D1A93AD0e4eC55Ed92E2b517ac7074BdFb` — enumerable on-chain via `SupervisorSet` events |
| Deployer address | `0x32f33F74436C2E8B7AB765B5ab354f333d49a674` (ownership transferred to multisig at tx `https://polygonscan.com/tx/0xf5a07463eaff2b73e3b50d76a02353f396e395e978835fb193581f889126f431`) |

> All role changes emit indexed events (`SupervisorSet`, `WalletLockSet`,
> `OwnershipTransferred`), so the full history of privileged configuration is
> independently reconstructable from the chain.

## Operational policy

- Pausing is reserved for security incidents (exploit, exchange breach, bridge failure)
  and is announced on official channels with rationale.
- Wallet freezing (`setLockedWalletEntity`) is used only for confirmed compromised
  wallets or legally compelled compliance actions, and blocks **outgoing transfers only**.
- Vesting locks follow the published tokenomics schedule; lock times can be extended,
  never shortened below the ordering constraints enforced on-chain.
- Burn operations are announced with tx hashes.

## Roadmap toward further decentralization

- [ ] Migrate owner to timelock-wrapped multisig
- [ ] Publish supervisor address registry on chrema.net
- [ ] Periodic third-party review of privileged operations
