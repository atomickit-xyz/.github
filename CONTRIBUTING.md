# Contributing

Thanks for helping. AtomicKit tracks a network that is still being built, so evidence matters more than opinions:

- **Network behaviour:** include the command you ran, the network (profile or RPC URL), and the node's exact
  response. `atomickit doctor --profile <name>` output is the best starting point.
- **Facts about New L1:** link the source (BNB docs, a BEP, a node response). Every fact in the project carries
  a status: confirmed, draft, candidate or unknown.
- **Code:** run `pnpm build && pnpm test` (and `pnpm rust:test` for the Rust port) before opening a pull request.
  The TypeScript and Rust codecs share test vectors; a codec change updates both.

Never paste private keys, seed phrases or keystore passwords into issues, even for devnet keys.
