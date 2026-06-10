# Example Domain Brain — Alkanes Protocol (Bitcoin metaprotocol)

> **This file is a worked EXAMPLE.** It is the author's real domain-brain for the alkanes
> Bitcoin metaprotocol, included so you can see what a good one looks like. Unless you work on
> alkanes, do not inject it — write your own `references/<your-domain>-brain.md` in this shape:
>
> - A header that tells the orchestrator WHEN to inject it and into WHICH agents.
> - A fenced `=== BRAIN ===` block of numbered, hard-won facts.
> - Every rule states its WHY — the real incident that produced it — so a zero-context agent
>   trusts it. "Costs a full day each" is what makes an agent actually follow rule #5.
> - Concrete recipes with copy-paste sources (file:line in YOUR repos), exact constants, exact
>   failure-signature strings to grep for.

**Inject this file** into ALL FOUR agents (Planner, Coder, Tester, Reviewer) **whenever the
feature touches alkanes** — any AMM / lending / vest / metaprotocol contract, any
`alkanes_simulate` / `metashrew_view` read, any protostone/cellpack build. Step 0d decides;
Step 0e pastes the block below verbatim under the sentinel. A non-alkanes feature pulls NONE
of this.

These are hard-won facts from two real DeFi ports. Every line states its WHY so a zero-context
agent trusts it.

=== ALKANES PROTOCOL BRAIN ===

**1. Broadcast ≠ executed.** A returned txid is NOT proof the contract did anything. Proven:
a lending Create broadcast a real txid every run while `get_factory_children` stayed `[]` —
opcode 0 hit `InitFactory` (a one-shot no-op), so no child spawned. The txid lied. The ONLY
proof of success is a read-back: trace the txid (`provider.traceOutpoint(txid:vout)` →
incoming_alkanes, storage writes, status) or read the contract's post-state via a WORKING
read layer (see #2/#3). NEVER report "deployed/created" off a txid alone.

**2. The devnet read-path via the SDK wrappers is BROKEN — do not use it.** On the in-browser /
in-node devnet harness, `provider.alkanesSimulate` and `provider.alkanesByAddress` return EMPTY
even for successfully deployed contracts and freshly-minted balances. Proven twice. The same
contract answers correctly over `metashrew_view("simulate")`. So on devnet:
  - reads → `metashrew_view("simulate", ...)` (recipe #3), NOT `provider.alkanesSimulate`
  - balances/held-NFTs → `alkanes_protorunesbyaddress` (recipe #4), NOT `provider.alkanesByAddress`
This is a network-correct ROUTE, not a fallback chain: mainnet uses the SDK path, devnet uses
the metashrew_view path. Pick by network; no chained backups.

**3. `metashrew_view("simulate")` recipe (the devnet-correct read).** Build a protobuf request:
field 4 = height (varint; `0` for height-free views), field 5 = the LEB128-encoded cellpack
calldata (`block, tx, opcode, ...args`), field 6 = txindex (`1`). POST as
`metashrew_view("simulate", "0x"+hex, "latest")`. The response is protobuf; field 3 (tag `0x1a`)
carries the execution data. A response that STARTS with `1a` and contains the ASCII marker
`ALKANES:` (`414c4b414e45533a` in hex) is a REVERT → treat as empty/null.
(In your own brain: point at the exact encoder/decoder helpers in YOUR repo here, file:line.)

**4. `alkanes_protorunesbyaddress` balance/held-NFT recipe.** POST with params
`[{ address, protocolTag: "1" }]`. Walk `result.result?.outpoints ?? result.outpoints` → for
each outpoint, `balance_sheet.cached.balances` (fallback `op.runes`) → entries are
`{ block, tx, amount }`. Match the alkane id you want, sum `amount` as BigInt. To enumerate
HELD auth-token NFTs, take every entry with `amount > 0`.

**5. Deploy failure signatures (memorize these — they cost a full day each).**
  - `ALKANES: revert: Extcall failed: unexpected end of file` = the contract tried to extcall a
    target whose bytecode is MISSING/EMPTY. Real case: an auth-token factory was never deployed,
    so every controller Initialize that minted an auth token rolled back forever. **Fix: deploy
    `alkanes_std_auth_token` at `0xffed` with init `[100]` FIRST**, before any contract that
    mints an auth token. `AUTH_TOKEN_FACTORY_ID = 0xffed`.
  - **CREATERESERVED initArgs MUST be a SUCCEEDING view opcode, NEVER empty.** CREATERESERVED
    executes even with empty calldata → dispatch falls through to opcode 0 → the deploy's init
    runs the WRONG handler (proven via a foreign-binary A/B). Pass a known-succeeding read
    opcode as the init arg (e.g. `[99]` GetName, `[100]`) so the deploy's init is a real no-op.

**6. Factory ↔ child marketplace pattern.** A single factory `4:F` spawns child contracts by
CLONING a template via `self.call(Cellpack{ target:{block:6, tx:template.tx}, inputs:[...] },
incoming_alkanes, fuel)` — block `6` resolves to the block-`4` template; the child lands at
`{block:2, seq}`. The host STAMPS `factory_alkane={block:4,tx:T}` into the child's storage —
exactly the indexer's `get_factory_children` edge. So **enumerate the marketplace with ONE
call** to `get_factory_children({factory:"4:F"})`; no custom index needed. Capture a child id
via `self.sequence()` BEFORE `self.call`. Confirm the factory's CREATE opcode against the
contract's OWN passing test before wiring the frontend — a real factory's create was opcode
**1**, NOT 0 (a one-shot boot init); pointing create at opcode 0 silently no-ops (see #1).

**7. coinType 0/1 split.** Same mnemonic + different coinType = completely different addresses.
The WASM provider uses **coinType=1** for regtest/devnet (taproot `m/86'/1'/0'/0/0`); the JS
SDK / UI uses **coinType=0** always. Get this wrong and "funded ≠ queried" — you mine BTC to
one taproot and read another and see zero. Do NOT change either side.

**8. Byte-vector tests pin to the RUST contract source layout.** Write read-path parsers against
test vectors that MIRROR the contract's exact LE byte layout — this catches silent parser bugs
no behavioral test will. Proven: mirroring one 144/176-byte view layout caught THREE real parser
bugs (a wrong read opcode; a swapped field order; an off-by-one state enum with an invented
state). Read the `.rs` source, mirror the layout in the vector, assert the parse.

=== END ALKANES PROTOCOL BRAIN ===
