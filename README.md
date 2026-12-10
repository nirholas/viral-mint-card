# Viral Mint Card

Viral Mint Card (the `viral-mint-card` repository) is a static browser tool that turns `key: value` lines about a coin (the built-in example has name, symbol, supply, decimals and fixedSupply) into a SHA-256 hashed JSON record with a fixed list of four Token-2022 step names, and measures it against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/viral-mint-card/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it makes no card and looks up no mint. The code draws no image, SVG or canvas, has no field for a mint address, and makes no network request, so the "launch facts" are only the lines you type, copied as text into a `token2022` object. They are "verifiable" only in the sense that the JSON carries a SHA-256 of your input: nothing is compared with chain data. The `atomicPlan` list is the same four labels for every input.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   name: First Culture Coin
   symbol: FIRST
   supply: 1000000
   decimals: 6
   fixedSupply: true
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`token`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as a `token2022` object, plus `atomicPlan`, a fixed list of four step names (`createMint`, `createATA`, `mintTo`, `setAuthority`) that is the same for every input. Values are copied as typed: nothing is checked against the Token-2022 program and no instruction is built.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `viral-mint-card-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not render a social card or image, look up or verify a mint on chain, create a mint, build or simulate a transaction, sign, or send anything. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/viral-mint-card
cd viral-mint-card
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Viral Mint Card?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records token parameters and a fixed list of step labels as a hashed JSON object and shows how it sizes against Solana transaction v1.

### Does it generate a social card image?

No. There is no drawing code and no image output. The only outputs are the JSON text on the page, a clipboard copy and a downloaded `viral-mint-card-payload.json`. Making a card from those facts would be a separate step.

### Can it take a mint address and check the launch facts?

No. There is no RPC call and nothing resolves a mint. You type the facts (name, symbol, supply and so on) yourself, so the hash proves only that the output came from that exact text, not that the facts are true.

### Does it create or launch a token?

No. The code has no network access, wallet signing or program instructions. `atomicPlan` is a list of four names (`createMint`, `createATA`, `mintTo`, `setAuthority`), not instructions, and `supply`, `decimals` and `fixedSupply` are not parsed as numbers or booleans, only copied.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `token2022` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/viral-mint-card&type=Date)](https://www.star-history.com/#nirholas/viral-mint-card&Date)

<!-- three.ws:growth -->
## Support the project

If viral-mint-card saves you time, **[star it on GitHub](https://github.com/nirholas/viral-mint-card)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=viral-mint-card%3A%20Hash%20coin%20facts%20into%20a%20JSON%20record%20with%20a%20fixed%20Token-2022%20step%20list&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fviral-mint-card) · [Share on Bluesky](https://bsky.app/intent/compose?text=viral-mint-card%3A%20Hash%20coin%20facts%20into%20a%20JSON%20record%20with%20a%20fixed%20Token-2022%20step%20list%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fviral-mint-card) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fviral-mint-card) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fviral-mint-card&t=viral-mint-card%3A%20Hash%20coin%20facts%20into%20a%20JSON%20record%20with%20a%20fixed%20Token-2022%20step%20list) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fviral-mint-card&title=viral-mint-card%3A%20Hash%20coin%20facts%20into%20a%20JSON%20record%20with%20a%20fixed%20Token-2022%20step%20list)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/viral-mint-card` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/viral-mint-card/issues) or [start a discussion](https://github.com/nirholas/viral-mint-card/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/viral-mint-card)](https://github.com/nirholas/viral-mint-card/graphs/contributors)

<!-- /three.ws:growth -->
