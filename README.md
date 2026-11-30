# Adam Sin & Saint Protocol

**Dual-chain transaction review prototype for Bitcoin and Ethereum.**

Adam Sin & Saint Protocol is a browser-based prototype that retrieves
address-related transaction data from public blockchain explorer APIs and
displays heuristic activity flags. It is an exploratory personal review tool,
not a forensic platform, financial product, or production-ready security
service. Heuristic results are signals to review, not findings or verdicts.

**Status:** Experimental prototype (package version `0.1.0`).

**Configured preview URL:** [GitHub Pages](https://dacameragirl.github.io/AdamSinAndSaintProtocol/).
It returned HTTP 200 on 2026-11-30, but its HTML references
`/src/ui/index.tsx` instead of a built Vite asset. That path returned
`application/octet-stream`, so the page is not verified as a working app.

**Screenshots:** No screenshot or demo image is currently committed to this
repository.

## Implemented features

- Accepts one Bitcoin address and/or one Ethereum address per analysis.
- Retrieves Bitcoin data from [mempool.space](https://mempool.space/) and
  Ethereum transaction/token-transfer data from the Etherscan API.
- Displays an overview, transaction timeline, heuristic flags ("ruptures"),
  asset list, and report view. Timeline filters support chain and direction;
  flag filters support chain and severity.
- Applies configurable-in-code rules to outbound transfers: native transfers
  over 5 BTC/ETH are marked high severity and over 1 BTC/ETH medium severity;
  token transfers over 10,000 units are high and over 1,000 units medium.
  Failed Ethereum transactions are also flagged, and asset balances over 10
  units receive a low-severity holding flag. These thresholds are simple
  heuristics and are not calibrated risk assessments.
- Exports report data as JSON and CSV. Analyst notes are included in the JSON
  export.
- Keeps up to five saved reports in the browser's `localStorage`.

The app does **not** implement token-approval analysis, full-wallet scanning,
multi-address entry in the UI, or independently verifiable digital signing.
Features described in old scenario text but not present in the implementation
should not be treated as available.

## Planned features

No approved project roadmap is documented. The unimplemented capabilities
listed above are limitations, not commitments or planned work.

## Screenshots and links

There are currently no checked-in screenshots or demo assets; the earlier
`docs/demo.gif` reference was removed because that file is not present in the
repository.

## Technology and architecture

- React 19, TypeScript, Vite 8
- Axios for explorer API requests
- Node.js and npm for development, tests, and builds

The application is a static browser frontend. `src/ui/` renders the dashboard;
`src/engine/AdamSinEngine.ts` fetches and normalizes data and applies the
heuristics; `src/infrastructure/chains/` contains the Bitcoin and Ethereum API
clients; `src/domain/` defines report entities. Reports and saved cases are
handled client-side; there is no application backend.

## Requirements and installation

Use Node.js 20.19+ or 22.12+ (required by the installed Vite 8 version) and npm.

```bash
git clone https://github.com/DaCameraGirl/AdamSinAndSaintProtocol.git
cd AdamSinAndSaintProtocol
npm ci
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). Enter
one or both chain addresses. An Etherscan API key can be entered in the UI for
Ethereum requests; the key is sent directly from the browser to the configured
Etherscan endpoint. The app does not require wallet connection or signing
transactions.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the browser app into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run typecheck` | Run the TypeScript compiler without emitting files |
| `npm test` | Run the configured Node test command (currently misconfigured; see below) |
| `npm run build:node` | Compile the TypeScript project for Node |

The repository contains one Ethereum transaction-mapping test and one
placeholder sanity test. The configured `npm test` command is misconfigured:
it invokes TypeScript with `--noEmit` and then expects compiled JavaScript in
`dist/tests/`. On Node 20 GitHub Actions it fails because those files do not
exist; on Node 24 the same command exited successfully but reported zero
tests. A manual compile-and-run (`npm run build:node` followed by
`node --test dist/tests/*.test.js`) executed both tests successfully during
this documentation review. The tests do not validate the analysis rules or the
accuracy/completeness of explorer data.

## Data, privacy, and security

- Entered addresses are public-chain identifiers and are sent to the
  corresponding third-party explorer API. The app uses `mempool.space` and
  `api.etherscan.io`; their availability, rate limits, and privacy practices
  apply.
- Saved reports, including entered addresses and fetched report data, are
  stored in browser `localStorage` under `adam-sin-cases` (up to five cases).
  Clearing site data removes those saved cases. Analyst notes are kept in page
  state and included in JSON export; they are not saved with cases.
- Do not enter secrets, seed phrases, private keys, confidential information,
  or sensitive case notes. Never reuse a privileged API credential in this
  public client.
- The report helper's current label `ECC-SHA512 (compat)` is not an accurate
  description of a verifiable public-key signature: the implementation hashes
  the report with SHA-512, then computes HMAC-SHA512 with a randomly generated
  in-memory key. Its `verify()` method is a stub that always returns `true`.
  The displayed digest/signature must not be relied on for authenticity,
  integrity verification, or evidence handling.
- This project is not suitable for financial decisions, incident response, or
  legal/forensic evidence without independent verification.

## Known limitations

- Results depend on third-party explorer responses. API errors are converted
  to empty results in the chain clients, which can make incomplete data appear
  like no activity.
- Requests are not paginated by the app; returned transaction history may be
  incomplete.
- Bitcoin activity normalization uses only the first input/output to identify
  direction and counterparty. Its displayed Bitcoin balance uses cumulative
  funded outputs rather than a net unspent balance.
- Token balances are reconstructed from returned transfer history, and the
  threshold rules compare token quantities without market-value context.
- The rules do not evaluate approvals, contract behavior, ownership, or
  transaction intent. No performance or forensic-accuracy claims have been
  established.

## Testing and verification

On 2026-11-30, with Node.js 24.15.0 and npm 11.15.0, `npm run typecheck` and
`npm run build` passed. The manual compile-and-run executed two tests, both
passing. `npm test` reported zero tests locally, and both Node 20 GitHub
Actions test runs for this documentation branch failed because
`dist/tests/*.test.js` was not created. The workflow also runs on pushes
(except `main`) and pull requests targeting `main`. The test-script failure
has not been changed in this documentation-only update.

## Deployment

The repository's `.github/workflows/deploy.yml` builds the Vite app and deploys
`dist/` to GitHub Pages when changes are pushed to `main`. Pull requests do not
deploy the application.

## License and attribution

The repository is licensed under the [MIT License](LICENSE). The license
identifies Angela Hudson as copyright holder.
