# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

BFTG (by RSquad) is a set of Free TON / Everscale smart contracts (written in
TON Solidity, a Solidity dialect for the TVM) implementing a contest and
jury-voting governance system, plus TypeScript integration tests that deploy
and exercise the contracts against a local `tondev` Node SE node. This repo
is marked **DEPRECATED** — treat it as a legacy codebase; don't assume
current best practices apply without checking.

The system relies on `crystal-smv`, a sibling project (an SMV/DAO proposal
and voting framework) that is pulled in as a **git submodule** at
`crystal-smv/`. BFTG contracts reference `crystal-smv/src/interfaces/*.sol`
directly, and tests import `crystal-smv/ton-packages/*.package.ts` and
`crystal-smv/tests/utils`.

## Setup

```bash
git submodule update --init      # crystal-smv is required to compile/test; it's not checked out by default
npm i                            # or `yarn` (recommended per README)
```

Requires `docker`, `node.js`, and `tondev` (`npm i -g tondev`) with a local
node running via `tondev se start`. Tests read connection/wallet info from a
`.env` file (gitignored) with `NETWORK`, `MULTISIG_ADDRESS`, `MULTISIG_PUBKEY`,
`MULTISIG_SECRET` — see README.md for the Node SE example values.

## Commands

```bash
npm run compile        # compiles src/*.sol -> ton-packages/*.package.ts (via @rsquad/ton-utils compile())
npm run test           # runs tests/**/*.test.ts with mocha + ts-node (300s timeout)
npm run test:compile   # compile then test
```

- There is no single-file/single-test npm script; run one test file directly with:
  `npx env TS_NODE_COMPILER_OPTIONS='{"module":"commonjs"}' mocha --exit -r ts-node/register -r dotenv/config -t 300000 tests/contest.test.ts`
- No lint script is configured. `.prettierrc` sets formatting (single quotes,
  no bracket spacing, trailing commas, 80 col, `arrowParens: avoid`) — run
  `npx prettier --write .` if reformatting; `.prettierignore` excludes `dist`
  and `*.json`.
- Tests are **integration tests against a live node**, not unit tests — they
  deploy real contracts, transfer TONs, and wait on-chain, so they need a
  running network (local Node SE or devnet per `NETWORK` in `.env`) and will
  fail/hang without one.

## Compilation model

`compile.js` is the source of truth for what actually gets built — it lists
contract names passed to `compile()`:

```js
compile(['TestDecode', 'ProposalFactory', 'BftgRootStore', 'BftgRoot', 'JuryGroup', 'Contest']);
```

Each name maps to `src/<Name>.sol` and produces `ton-packages/<Name>.package.ts`
(a generated `{abi, image}` module, imported directly by tests). **The
generated `ton-packages/*.package.ts` files are committed to git** — after
editing a `.sol` file, run `npm run compile` and commit the regenerated
package file(s) alongside the source change, or tests will silently run
against stale bytecode/ABI.

`Group.sol` and `Juror.sol` in `src/` are **not** in the `compile.js` list
and import interfaces (`IGroup.sol`, `IVote.sol`, unqualified `Base.sol`)
that don't exist elsewhere in the tree — they are orphaned/legacy files that
will not compile as-is. Don't assume every file under `src/` is live.

## Contract architecture

Contracts communicate exclusively through **async external/internal TON
messages**, not direct calls — every cross-contract "call" is a message send
with an attached value, an optional callback interface, and (often) an
`onBounce` handler for the failure path. When adding new cross-contract
interactions, follow this pattern rather than assuming synchronous calls.

Deterministic addressing: contract addresses are computed off-chain/on-chain
via `tvm.buildStateInit` + `tvm.hash`, not tracked in a registry. Each
resolver contract (`src/resolvers/*.sol`) encapsulates this for one child
contract type:
- `ContestResolver` → computes `Contest` addresses from `(addrBftgRoot, id)`.
- `JuryGroupResolver` → computes `JuryGroup` addresses from `(tag, deployer)`.
- `GroupResolver` → likewise for `Group`.

The deployer's address is embedded into the child's **code salt**
(`tvm.setCodeSalt`), not passed as a constructor argument, and the child
contract recovers it via `tvm.codeSalt(tvm.code())` in its constructor to
verify `msg.sender`. This salting pattern is how `Contest` and `JuryGroup`
authenticate their deployer without external state.

Core flow (see `tests/init.chunk.ts` for the reference deployment sequence):
1. **`BftgRootStore`** holds canonical contract code (`Contest`, `JuryGroup`)
   and pushes it out via `queryCode`/`updateCode` to subscribers.
2. **`BftgRoot`** is the system root: it requests code from `BftgRootStore`
   during construction, tracks readiness with a bitmask in `Checks.sol`
   (`_checkList`, cleared bit by bit via `_passCheck`, `_isCheckListEmpty`;
   `_onInit` flips `_inited` once all required code has arrived), deploys
   `Contest` instances, and mediates `JuryGroup` membership registration.
   It also implements the `IClient`/proposal callbacks
   (`onProposalPassed`/`onProposalNotPassed`/`onProposalDeployed`) — SMV
   proposals of type `'contest'` decode a `ContestProposalSpecific` payload
   and trigger `_deployContest`.
2. **`ProposalFactory`** (deployed independently, wired to `crystal-smv`'s
   `SmvRoot`) is the entry point for creating a governance proposal that,
   once passed, causes `BftgRoot` to deploy a new `Contest`.
3. **`Contest`** runs a fixed state machine (`ContestStage`: New → Underway →
   Voting → Reveal → Slashing → Rank/Reward, see the `ANCHOR <Stage>`
   comment banners in `Contest.sol`): it pulls jury members from `JuryGroup`
   instances by tag, collects submissions, hidden-then-revealed votes
   (`hashVote` commit/reveal), slashes outlier jurors, computes rewards, and
   pays them out. Also implements the `IBftgRootStoreCallback` init pattern
   itself (own `_checkList`/`_onInit`) to fetch `JuryGroup` code before
   activating.
4. **`JuryGroup`** holds staked members per `tag` and reports them back to
   whoever asked (`Contest` or `BftgRoot`) via `getMembersCallback`.

Files are organized with `ANCHOR <Section>` banner comments (see
`BftgRoot.sol`, `Contest.sol`) marking logical sections (Checks, Init,
Bounce, stage-specific logic, Getters) — follow this convention when adding
substantial new sections to a contract.

Error codes are centralized in `src/Errors.sol` (`library Errors`) — prefer
adding new codes there over inline magic numbers, though a fair amount of
existing code still uses inline `require(..., <number>)`. Fee/value
constants live in `src/Fees.sol` and `src/Base.sol` (`Base` also defines
shared modifiers: `signed`, `accept`, `onlyContract`, `onlyMe`).

## TypeScript test/utility layer

- `utils/client.ts` — `createClient()` builds a `TonClient` from `NETWORK`
  env var (`LOCAL`/`DEVNET`/`MAINNET` → URLs in `NETWORK_MAP`).
- `utils/ton-contract.ts` — `TonContract` wraps a deployed/undeployed
  contract: `calcAddress`, `deploy`, `call` (signed, processed on-chain),
  `run` (local TVM call, no signing, used for view/getter functions), `send`,
  `getBalance`.
- `utils/net.ts` — `callThroughMultisig` sends a message via the
  `SafeMultisigWallet` (`sendTransaction`) and waits for the resulting
  transaction; `waitForTransaction`/`waitForMessage` poll GraphQL collections.
- `utils/common.ts` — `logGetter`/`logPubGetter` print a contract getter's
  decoded result; `sleep`.
- `utils/convert.ts` — hex/base64/utf8 conversion helpers used to build test
  payloads.
- `tests/init.chunk.ts` — shared deployment routine (deploys
  `BftgRootStore`, `BftgRoot`, `SmvRootStore`, `SmvRoot`, `ProposalFactory`,
  wires codes together) reused by `tests/main.test.ts` and
  `tests/contest.test.ts`. All contract funding goes through a
  `SafeMultisigWallet` (`smcSafeMultisigWallet`) whose address/keys come from
  `.env`.
- `tests/utils/index.ts` — `deployDirectly` deploys a contract funded through
  the multisig without going through the `crystal-smv` proposal flow; used
  for `ProposalFactory` in `init.chunk.ts`.
- `tests/pow/decode.test.ts` and `src/TestDecode.sol` exist specifically to
  test TVM cell encode/decode of structs — extend `TestDecode.sol` when you
  need to verify a new struct's on-chain serialization.

When writing a new integration test, follow the existing pattern: build a
`TonClient` via `createClient()`, construct a `SafeMultisigWallet`
`TonContract` from `.env` credentials, run (or reuse) `init.chunk.ts`, then
fund/deploy/call the contract under test the same way `contest.test.ts` does.
