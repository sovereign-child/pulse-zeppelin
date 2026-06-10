# Contributing to Pulse-Zeppelin

## Before you start

Read the project [README](README.md) and the [contracts README](src/README.md). The library is intentionally narrow: PulseChain-specific contracts, plus general-purpose contracts that fill gaps OpenZeppelin doesn't cover. If a contract already exists in OpenZeppelin and works on PulseChain unchanged, don't reimplement it here.

## Local setup

```bash
# Foundry deps
forge install foundry-rs/forge-std
forge install OpenZeppelin/openzeppelin-contracts

# Sanity check
forge build
forge test
forge fmt --check
```

## Adding a contract

1. Place the source file under `src/<category>/`.
2. Write a test at `test/<category>/<Name>.t.sol`. Aim for branch coverage on every external function plus fuzz tests where there are numeric inputs.
3. Document every external/public function with NatSpec.
4. Run `forge fmt`, `forge test`, `forge fmt --check`.
5. Open a PR.

## Style

- Solidity `^0.8.27`.
- One contract per file; file name matches the contract name.
- Errors as `error` types (not strings).
- No proxies unless explicitly justified in the PR.
- Constants in SCREAMING_SNAKE_CASE; storage variables in `camelCase`.

## Review

PRs need at least one reviewer for non-trivial changes. Security-sensitive contracts should reference an audit or formal-verification artifact when one exists.

## Security

If you find a vulnerability, **do not** open a public issue. Follow [SECURITY.md](SECURITY.md).
