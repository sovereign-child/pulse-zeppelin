# Pulse-Zeppelin

A library of reusable, security-focused smart contracts for the PulseChain ecosystem.

The goal is to give PulseChain developers the kind of safe defaults OpenZeppelin gives Ethereum developers — with PulseChain-specific patterns added for things OpenZeppelin doesn't cover.

## What's in here

- **`src/access/`** — ownership, roles, access control.
- **`src/token/`** — PRC-20 / PRC-721 / PRC-1155 building blocks.
- **`src/utils/`** — common helpers (math, arrays, address utilities, reentrancy guards).
- **`src/pulsechain/`** — PulseChain-specific contracts: PulseX integrations, bridge helpers, validator-aware patterns, PLS handling.

## Status

Early. Contracts are added as they're needed for real projects (Shadow being the first internal consumer). Treat anything here as **unaudited** until a release explicitly states otherwise.

## Use it

```bash
forge install sovereign-child/pulse-zeppelin
```

In your Solidity:

```solidity
import "pulse-zeppelin/access/Ownable.sol";
import "pulse-zeppelin/pulsechain/PulseXRouter.sol";
```

## Contributing

PRs welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Security-sensitive issues should follow [SECURITY.md](SECURITY.md).

## License

MIT. Same as OpenZeppelin, for maximum reuse.

## Relationship to OpenZeppelin

If a contract you need exists in OpenZeppelin and works on PulseChain unchanged, **just use OpenZeppelin**. This library exists for contracts that are either (a) PulseChain-specific, (b) not yet in OpenZeppelin, or (c) tuned differently for PulseChain's use cases.
