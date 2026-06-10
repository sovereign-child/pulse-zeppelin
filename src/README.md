# Pulse-Zeppelin Contracts

## Categories

- **`access/`** — Ownership, role-based access control, multisig helpers.
- **`token/`** — PRC-20, PRC-721, PRC-1155 building blocks. Use OpenZeppelin for the boilerplate; this is for PulseChain-specific tuning.
- **`utils/`** — Math, arrays, address utilities, reentrancy guards.
- **`pulsechain/`** — PulseChain-ecosystem contracts. PulseX router/factory interfaces and integration helpers, bridge integration, validator interaction, PLS handling.

## Conventions

- Solidity `^0.8.27`. Match `foundry.toml`.
- One contract per file. Filename matches contract name.
- Every contract has at least one test in `test/` mirroring its path.
- NatSpec on every external/public function.
- No proxies unless explicitly justified — most contracts here are libraries or stateless utilities.

## Adding a contract

1. Place it under the right category.
2. Add a test file at `test/<category>/<Name>.t.sol`.
3. Run `forge fmt && forge test`.
4. Open a PR. See [CONTRIBUTING.md](../CONTRIBUTING.md).
