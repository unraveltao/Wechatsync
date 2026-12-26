# Wechatsync Fork — Project Retirement Archive

## Status and scope

- Effective retirement decision: 2026-12-26 (UTC+08).
- Canonical fork: [unraveltao/Wechatsync](https://github.com/unraveltao/Wechatsync), default branch `v2`; upstream: [wechatsync/Wechatsync](https://github.com/wechatsync/Wechatsync).
- Reason: independent feature development and project-management tracking are retired. Keep using the tested local custom extension and follow upstream updates; retain the minimal draft-protection patch until upstream adopts or supersedes it. This is not a product shutdown, repository deletion, or assertion that every planned feature was finished.
- License remains GPL-3.0, inherited from upstream.

## Recoverable baselines

| Item | Exact reference |
| --- | --- |
| Upstream and fork baseline before archive-only changes | [f6ff0b05675a532f5e9b6dbb24d29cb6d7d19e3b](https://github.com/wechatsync/Wechatsync/commit/f6ff0b05675a532f5e9b6dbb24d29cb6d7d19e3b) |
| Tested custom contribution branch | [feature/draft-idempotency](https://github.com/unraveltao/Wechatsync/tree/feature/draft-idempotency) |
| Contribution source | [1daa9dd49695fab11dc2171d28c4e22bee55eef1](https://github.com/unraveltao/Wechatsync/tree/1daa9dd49695fab11dc2171d28c4e22bee55eef1) |
| Upstream contribution | [PR #264](https://github.com/wechatsync/Wechatsync/pull/264) targeting `v2` |
| Component versions | CLI and MCP 1.2.1; extension 2.0.11 (custom capabilities distinguish it from the store build) |

The contribution has seven commits, 15 files, 543 additions and four deletions relative to the upstream baseline. At retirement inspection it was open, draft, mergeable, and had no recorded maintainer review or GitHub CI run; moving it to ready-for-review was requested but the connected upstream repository permission was read-only. Check its live status rather than assuming acceptance. The documentation-only retirement commits on `v2` are not the installed application's baseline.

## What was verified

- The local development cycle built four packages and passed Core 72/72, MCP 10/10 and Extension 37/37 tests (119 total), plus Core and Extension type checks. This is historical local acceptance, not a CI result.
- Actual Zhihu and WeChat draft-only workflows were exercised. Same-content replay returned prior draft IDs without another draft creation; WeChat's uncertain result was reconciled after manual confirmation. The actual remote verification scope was only these two platforms.
- A four-platform offline matrix executed real adapter code with mocked HTTP and showed two same-input calls with one create; the independent-process recovery experiment reproduced uncertain receipts and blocked blind retry. CSDN/Juejin were not tested with live publishing accounts.
- See the [public PR evidence and scope](https://github.com/wechatsync/Wechatsync/pull/264) and [technical documentation](https://github.com/unraveltao/Wechatsync/blob/1daa9dd49695fab11dc2171d28c4e22bee55eef1/docs/draft-idempotency.md). No real account IDs, article contents, credentials, environment secrets or private test records belong in this public archive.

## Known gaps and constraints

- Conservative local creation protection, not remote exactly-once. No automatic remote draft existence checks, updates, deletions or recreation; no cross-browser-profile coordination; explicit stable article ID, lifecycle APIs, independent confirmation UI, and broader observability remain unfinished.
- Source URL/title fallback may collide or miss renames. A content change or unknown receipt intentionally blocks further creation. The extraction tool returned a non-target tab during local testing and remains a known defect.
- Blog approval and formal publication remain human-controlled. Draft-only, no automatic formal publish; only current authorized accounts and platforms. Do not bypass protection or reset the ledger merely to retry.
- The custom extension's persistent storage, current browser profile and local authenticated bridge configuration are live runtime state, not disposable development data. Preserve them, the installed extension directory and CLI/MCP launch targets until a replacement is separately verified. Do not export or expose secrets.

## Recovery and future maintenance

1. Clone the canonical fork; inspect upstream and live PR status. Use the exact contribution source above for recovery, rather than assuming default `v2` contains the custom patch.
2. Use Node.js 22 and pnpm 9; install from the locked dependency file. From the repository root:

   ```bash
   pnpm install --frozen-lockfile
   pnpm --filter @wechatsync/core exec vitest run
   pnpm --filter @wechatsync/mcp-server build
   pnpm --filter @wechatsync/mcp-server test
   pnpm --filter @wechatsync/cli build
   pnpm --filter @wechatsync/extension build
   pnpm --filter @wechatsync/extension test
   node packages/extension/test/draft-idempotency-evidence.mjs
   ```

3. Check the custom extension exposes `draftIdempotencyV1` and `draftReconcileV1`. Keep the existing extension profile, account identity, pairing and ledger; inspect the actual installed path before reloading. First test with offline fixtures. Any real account test must be authorized and save drafts only.
4. When upstream changes, compare source to the contribution baseline and test conflicts in an isolated branch. If PR #264 is accepted, verify upstream actually contains equivalent protection before replacing the installed build. Otherwise carry the minimal patch and retest. Do not force-sync away the archive documentation or delete the contribution branch while the PR is open.
5. Revival is a separate owner decision; preserve the fork and history. No development is automatically resumed. At retirement no revival has occurred.
