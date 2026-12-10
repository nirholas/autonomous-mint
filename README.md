# Autonomous Mint

Autonomous Mint is a static browser tool that turns `key: value` lines describing an agent (a name, an endpoint, capabilities, or any limits you choose to write down) into a SHA-256 hashed JSON envelope with an `agent` object, and checks the envelope's size against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/autonomous-mint/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the tagline about a bounded policy for issuing collectibles, the code enforces nothing and mints nothing. A limit you type, such as `maxMintsPerDay: 3`, is copied into the JSON as text and nothing reads it. `owner` is the fixed label `wallet-signature-required`: no key is checked and no signature is requested.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   name: atlas
   endpoint: https://agent.example/.well-known/agent.json
   capabilities: research, trade-simulation, alerts
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`agent`), a `createdAt` timestamp, `contentHash` (`sha256:` plus the SHA-256 of your trimmed input text, via Web Crypto), plus your lines as an `agent` object (every value is a string: `capabilities: research, alerts` stays one string, not a list), and `owner: "wallet-signature-required"`, a fixed label (no key or signature is checked). Lines with no `:` or `=` are left out of the object but still count toward the hash.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `autonomous-mint-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not enforce a mint policy, mint or issue anything, check an owner, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/autonomous-mint
cd autonomous-mint
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Autonomous Mint?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that parses `key: value` lines into an `agent` object inside a hashed JSON envelope and shows how the envelope sizes against Solana transaction v1.

### Does it limit what an agent can mint?

No. Nothing in the code enforces, evaluates or stores a policy. The default example is an agent profile (`name`, `endpoint`, `capabilities`), not a mint policy. If you type a limit such as `maxMintsPerDay: 3`, it lands in the `agent` object as a string and nothing acts on it. The tagline describes the idea the prototype started from, not a feature.

### Where does the `owner` field come from?

It is always the fixed string `wallet-signature-required`. Connecting a wallet does not change it: the connected address only appears on the button and is never written into the JSON. Because nothing is signed, the output proves no ownership.

### Is the output deterministic?

Only partly. The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `agent` object (they still count toward the content hash), and a repeated key keeps its last value.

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

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/autonomous-mint&type=Date)](https://www.star-history.com/#nirholas/autonomous-mint&Date)

<!-- three.ws:growth -->
## Support the project

If autonomous-mint saves you time, **[star it on GitHub](https://github.com/nirholas/autonomous-mint)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=autonomous-mint%3A%20Turn%20agent%20key%3A%20value%20lines%20into%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fautonomous-mint) · [Share on Bluesky](https://bsky.app/intent/compose?text=autonomous-mint%3A%20Turn%20agent%20key%3A%20value%20lines%20into%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fautonomous-mint) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fautonomous-mint) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fautonomous-mint&t=autonomous-mint%3A%20Turn%20agent%20key%3A%20value%20lines%20into%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fautonomous-mint&title=autonomous-mint%3A%20Turn%20agent%20key%3A%20value%20lines%20into%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/autonomous-mint` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/autonomous-mint/issues) or [start a discussion](https://github.com/nirholas/autonomous-mint/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/autonomous-mint)](https://github.com/nirholas/autonomous-mint/graphs/contributors)

<!-- /three.ws:growth -->
