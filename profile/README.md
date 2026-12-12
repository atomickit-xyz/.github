<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atomickit-xyz/.github/main/profile/banner-dark.png">
  <img src="https://raw.githubusercontent.com/atomickit-xyz/.github/main/profile/banner-light.png" width="100%" alt="AtomicKit: check the network before you sign. Independent, devnet only, pre-1.0. Every fact is marked confirmed, draft, candidate or unknown.">
</picture>

**Independent** TypeScript SDK, CLI and post-quantum readiness scanner for BNB Chain **New L1**, with a Rust port.
Not affiliated with or endorsed by BNB Chain.

> **Pre-1.0, devnet only.** Do not use keys that control real value. Parts of New L1 are unpublished: AtomicKit labels every assumption and refuses to sign until it has checked the network.

**What it does**

- Builds New L1's native `0x76` batches (1 to 64 calls in one transaction, with sponsored fees) and Gateway bundles.
- `atomickit doctor` checks a network before you sign: chain ID, genesis, methods, Gateway, post-quantum precompiles.
- `atomickit codec-probe` asks a node whether it accepts our encoding, with no funds needed.
- `atomickit scan` finds what breaks when accounts move to post-quantum keys: in Solidity, off-chain code and deployed bytecode.

**Try it**

```bash
npx @atomickit/newl1-cli doctor --profile bsc-testnet
npx @atomickit/newl1-cli scan ./contracts
```

Or check a deployed contract in your browser: [atomickit.xyz/scan](https://atomickit.xyz/scan/).

**Links**

[Repository](https://github.com/atomickit-xyz/atomickit) ·
[Website](https://atomickit.xyz) ·
[npm](https://www.npmjs.com/org/atomickit) ·
[X: @atomickit_xyz](https://x.com/atomickit_xyz) ·
[Security](https://github.com/atomickit-xyz/atomickit/security/advisories/new)
