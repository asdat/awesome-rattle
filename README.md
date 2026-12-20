# Awesome Rattle

[Open Playground](https://asdat.github.io/rattle-playground/) · [ASDAT on GitHub](https://github.com/asdat) · [Anthropic Rattle](https://github.com/anthropics/rattle)

A community guide to writing, running and checking programs in Rattle. Start with a two-line change in the browser or inspect a real AnTT proof run. This independent collection includes tools and examples maintained by ASDAT.

## Start here

1. Open [Playground](https://asdat.github.io/rattle-playground/) and select **Broken recipe**. The contract says dismantling returns three ore. The code returns two.
2. Change `ore + 2` to `ore + 3` in the body and press **Check inputs**. The checker tries every eligible input for this small function.
3. See how [Economy](https://github.com/asdat-games/rattle-economy) expresses the same rule across two inventories using u64 counters. Read the [native verification workflow](https://github.com/asdat-games/rattle-economy/actions/workflows/native.yml) to see how the compiler checks its contracts.

## Tools

| Project | What to try | Evidence |
| --- | --- | --- |
| [setup-rattle](https://github.com/asdat/setup-rattle) | Install a pinned compiler and source tree on Linux | [Installer tests](https://github.com/asdat/setup-rattle/actions/workflows/test.yml) |
| [Playground](https://github.com/asdat/rattle-playground) | Edit and exhaustively check small arithmetic functions | [Browser app](https://asdat.github.io/rattle-playground/) |
| [Contracts](https://github.com/asdat/rattle-contracts) | Read the caller obligations for transfers, splitting and limits | [Native checks](https://github.com/asdat/rattle-contracts/actions/workflows/native.yml) |

## Applications

[**Agent Runtime**](https://github.com/asdat/rattle-agent-runtime) combines Retry Guard, Circuit Breaker, Idempotency, Secret Guard, Sandbox, Workflow, Consensus, Data Firewall and Quota Pool in one decision. The MCP proxy adds delegation, escalation, agent routing, audit sequencing and receipt checks. A lost response keeps the original ticket pending until an operator verifies the result. [Open Playground](https://asdat.github.io/rattle-agent-runtime/) or [connect an agent](https://github.com/asdat/rattle-agent-runtime/blob/main/INTEGRATION.md).

The [1.0 release candidate](https://github.com/asdat/rattle-agent-runtime/releases/tag/v1.0.0-rc.1) adds reviewed policy batches, optional chat approvals and telemetry. Its proofs cover decision logic. Storage, transport and provider behavior require separate validation.

[Team console tour](https://asdat.github.io/rattle-agent-runtime/team-guide.html) · [Private pilot](https://github.com/asdat/rattle-agent-runtime/tree/v1.0.0-rc.1/deploy) · [Retry experiments](https://github.com/asdat/rattle-agent-runtime/blob/v1.0.0-rc.1/RETRY.md)

| Project | Question | Evidence |
| --- | --- | --- |
| [Payment Guard](https://github.com/asdat/rattle-payment-guard) | Can two concurrent retries debit the same payment ticket twice? | [AnTT](https://github.com/asdat/rattle-payment-guard/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-payment-guard/actions/workflows/check.yml) |
| [Agent Runtime & Firewall](https://github.com/asdat/rattle-agent-runtime) · [Guide](https://asdat.github.io/rattle-agent-runtime/guide.html) · [Benchmarks](https://github.com/asdat/rattle-agent-runtime/blob/main/BENCHMARKS.md) | Does approval for ticket 1 ever unlock a high-risk call on ticket 2? | [AnTT](https://github.com/asdat/rattle-agent-runtime/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-agent-runtime/actions/workflows/check.yml) |
| [Token Meter](https://github.com/asdat/rattle-token-meter) | How much does a request cost when input already includes cache hits? | [AnTT](https://github.com/asdat/rattle-token-meter/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-token-meter/actions/workflows/check.yml) |
| [Quota Pool](https://github.com/asdat/rattle-quota-pool) | Can an agent draw more than its limit from a shared pool? | [AnTT](https://github.com/asdat/rattle-quota-pool/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-quota-pool/actions/workflows/check.yml) |
| [Usage Ledger](https://github.com/asdat/rattle-usage-ledger) | What happens when the same cumulative report arrives twice? | [AnTT](https://github.com/asdat/rattle-usage-ledger/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-usage-ledger/actions/workflows/check.yml) |
| [Kill Switch](https://github.com/asdat/rattle-kill-switch) | Can a job queued before an emergency stop run with its original ticket after restart? | [AnTT](https://github.com/asdat/rattle-kill-switch/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-kill-switch/actions/workflows/check.yml) |
| [Approval](https://github.com/asdat/rattle-approval) | Can a reviewer veto an action after both votes but before the author uses the approval? | [AnTT](https://github.com/asdat/rattle-approval/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-approval/actions/workflows/check.yml) |
| [Rate Limiter](https://github.com/asdat/rattle-rate-limiter) | How soon can an agent retry a request that costs five tokens when only three are left? | [AnTT](https://github.com/asdat/rattle-rate-limiter/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-rate-limiter/actions/workflows/check.yml) |
| [Permissions](https://github.com/asdat/rattle-permissions) | Can an analyst keep reading after an intermediate grant is revoked? | [AnTT](https://github.com/asdat/rattle-permissions/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-permissions/actions/workflows/check.yml) |
| [AI Budget](https://github.com/asdat/rattle-ai-budget) | Can two agents share one spending cap without paying the same invoice twice? | [AnTT](https://github.com/asdat/rattle-ai-budget/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-ai-budget/actions/workflows/check.yml) |
| [Agent Guard](https://github.com/asdat/rattle-agent-guard) | Can an agent reuse a write approval for a different target? | [AnTT](https://github.com/asdat/rattle-agent-guard/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-agent-guard/actions/workflows/check.yml) |
| [Ledger](https://github.com/asdat/rattle-ledger) | Can a payment of 70 be refunded by 30 and then 41? | [AnTT](https://github.com/asdat/rattle-ledger/actions/workflows/native.yml) · [Z3](https://github.com/asdat/rattle-ledger/actions/workflows/check.yml) |
| [Economy](https://github.com/asdat-games/rattle-economy) | Can crafting, selling and dismantling create ore or coins? | [AnTT](https://github.com/asdat-games/rattle-economy/actions/workflows/native.yml) · [Z3](https://github.com/asdat-games/rattle-economy/actions/workflows/check.yml) |
| [Escrow](https://github.com/asdat/rattle-escrow) | Can a seller release the buyer’s held funds to themselves? | [Native checks](https://github.com/asdat/rattle-escrow/actions/workflows/native.yml) |
| [Booking](https://github.com/asdat/rattle-booking) | Can adjacent bookings touch without overlapping? | [Native checks](https://github.com/asdat/rattle-booking/actions/workflows/native.yml) |
| [Arcade](https://github.com/asdat-games/rattle-arcade) | Can one seed reproduce a sprite sheet, a maze and a mountain scene? | [SVG examples](https://github.com/asdat-games/rattle-arcade/tree/main/previews) |

[![Mountain skyline generated by Ridge with seed 42](ridge.svg)](https://github.com/asdat-games/rattle-arcade/blob/main/ridge.rt)

*Ridge, seed 42. Open the image to read the generator.*

## Reading the results

- **Native Rattle** checks the contracts written in the .rt files with AnTT. Check the job and commit before relying on a result. The host application, storage and concurrent callers are outside the library contracts.
- **Symbolic checks** use Z3, a small source interpreter and Rust MIR. They include separate specifications of which operations should succeed.
- **Playground** enumerates bounded inputs in a browser. **Example tests** exercise selected cases using a local Rust build. Both are useful while editing.

## Upstream references

[Language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) · [AnTT](https://github.com/anthropics/rattle/tree/main/antt) · [Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) · [Compiler bootstrap](https://github.com/anthropics/rattle/tree/main/rattle/bootstrap)

Rattle is a research preview. Use trusted code and isolated runners. To suggest a project, [open an issue](https://github.com/asdat/awesome-rattle/issues/new) with a source link, a reproducible example and the scope of any claims.

[Apache 2.0](LICENSE) · Artwork from [Rattle Arcade](https://github.com/asdat-games/rattle-arcade).
