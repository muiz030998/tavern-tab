# 🍺 Tavern Tab

**Group bills, split exactly and settled in as few payments as possible — in one Gno realm, with no custody, no fees and no spreadsheet.**

> **Live realm (Onyx testnet):** _deployment link added at submission_ —
> `gno.land/r/g15tesxqd46zlnjmx0tucxeav9qmcpjycp2ms65m/taverntab`
> **Interactive demo:** open [`demo/index.html`](demo/index.html) — no build step, no network.
> **Tests:** 12/12, including 4,000 property-test ledgers and all 1,178 single-character address typos.

![Tavern Tab demo](01-demo.png)

## The problem is older than blockchains

Four friends share a villa, a hackathon weekend, a studio. Everyone fronts
something; nobody fronts everything. At the end there is a spreadsheet, a
group chat, eleven *"you owe me"* messages, and one ugnot of rounding error
that two people will argue about on principle.

The existing answers each give something up. Splitwise keeps your ledger on
someone else's server and still leaves you to make the payments by hand.
Escrow contracts ask you to trust a pot of money. Tavern Tab keeps the ledger
where everyone can read it and nobody can quietly edit it — and never holds
an ugnot of anyone's money.

## What it does

1. **Open a tab** with your friends' addresses. Every address is
   **bech32-checksum-verified on-chain**, so a mistyped character is a
   rejected transaction instead of money sent to an address nobody owns.
2. **Record expenses as they happen** — who fronted it, how much, and how it
   splits: equally, across a subset, or with weights (*"Bimo took the big
   room, double share; Dimas arrived day two"* is `#1,#2:2,#3`). Members are
   `#2`, not 40 characters of bech32, because nobody retypes that at a dinner
   table.
3. **Ask who owes whom.** The realm nets the entire history and answers with
   a settlement plan of **at most n−1 payments** for n people, exact matches
   first, with the copy-paste `gnokey` command for every line already filled
   in.
4. **Pay your line through the realm.** Your coins are forwarded to your
   creditor **in the same transaction** and the payment is written into the
   ledger. The amount is capped at what can legitimately move between you two
   right now, so double-paying, paying the wrong person, or paying last
   week's number are rejected transactions — not awkward conversations.

In the demo ledger: **8 expenses, 21 individual obligations, 220.000004 GNOT
— resolved into 2 remaining payments**, after one friend already settled for
real. A second tab sits next to it, fully settled and closed.

![The realm on gnoweb](02-realm-tab.png)

![The tavern home page on gnoweb](03-realm-home.png)

## The two hard parts, done properly

**Splitting without losing money.** 100 ugnot three ways is not 33.333… — on
a blockchain it has to be integers that sum to 100. Tavern Tab uses
**largest-remainder apportionment**, the method parliaments use for seats:
everyone gets the floor of their exact share, then the leftover ugnot go one
each to the largest fractional remainders, ties by member order. Shares are
fixed when the expense is recorded and never move again. 100 split three ways
is **34/33/33**, never 33/33/33 and a shrug.

**Settling without eleven transfers.** Balances are always derived from the
full ledger (never cached, so they cannot drift), then netted: exact
debtor/creditor matches pay each other directly, a greedy sweep finishes the
rest.

> **Honesty note.** The *globally* smallest number of payments is NP-hard in
> general — it contains subset-sum — so any bill splitter claiming it
> on-chain is bluffing. Tavern Tab promises what its tests verify: every
> payment positive and debtor→creditor, **never more than n−1 payments**,
> every balance zeroed to the ugnot, deterministic output. Exact-match-first
> greedy is optimal in the cases people actually notice.

## Why this belongs on Gno

- **The ledger is the contract.** All source is public and readable in an
  afternoon: four files, no dependencies beyond the standard library, no
  admin key, no fee, no token, no upgrade path. The deployer cannot touch a
  tab, a balance, or an ugnot.
- **No custody, by construction.** There is no escrow to drain. `Pay` requires
  a direct user call (`IsUserCall`, the same guard as the official disperse
  demo), exactly one positive ugnot amount, and forwards it in the same
  transaction. The tests assert the realm balance is zero after every payment.
- **Render is the product.** No frontend is required: the realm's own gnoweb
  pages show balances, the plan, the full ledger and the exact commands.
  User text is Markdown-escaped at render time, so a tab called
  `x | [claim your prize](https://evil)` renders as boring text.
- **Mistakes stay visible.** Voided expenses keep their row and their reason,
  and if money already moved against one, the plan calmly points the other
  way. A ledger you can silently rewrite is a spreadsheet.

## Try it in two minutes

**Simulator (no chain, no key):** open `demo/index.html`. It runs the realm's
exact integer maths in BigInt — verified against the Gno test vectors and the
on-chain plan — on the same demo ledger. Add a weighted expense, void one,
pay a line of the plan; every action prints the real `gnokey` command.

**On-chain (Onyx testnet):** get test GNOT from the
[faucet](https://faucet.gno.land/), then:

```bash
PKG="gno.land/r/g15tesxqd46zlnjmx0tucxeav9qmcpjycp2ms65m/taverntab"
FLAGS="-gas-fee 60000ugnot -gas-wanted 60000000 -broadcast -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443"

# Open a tab (you are member #1)
gnokey maketx call -pkgpath "$PKG" -func CreateTab \
  -args "Hackathon weekend" -args "Villa, food, taxis" \
  -args "g1friend…,g1otherfriend…" $FLAGS <your-key>

# Bimo (#2) fronted the villa; #1, #2 (double share) and #3 split 120 GNOT
gnokey maketx call -pkgpath "$PKG" -func AddExpense \
  -args 1 -args "Villa, 2 nights" -args 120000000 -args "#2" -args "#1,#2:2,#3" -args "" \
  $FLAGS <your-key>

# Read the plan — no key, no gas
gnokey query vm/qeval -remote https://rpc.onyx.testnets.gno.land:443 \
  -data "$PKG.SettlementPlan(1)"

# Pay your line exactly as printed on the tab page
gnokey maketx call -pkgpath "$PKG" -func Pay \
  -args 1 -args "#2" -send 43750001ugnot $FLAGS <your-key>
```

Amounts are ugnot (1 GNOT = 1,000,000 ugnot). Read-only queries:
`Balances(id)`, `SettlementPlan(id)`, `ExportCSV(id)`, `BalanceOf(id, "#2")`,
`IsSettled(id)`, `Stats()` — CSV out, for spreadsheets and auditors.

## Rules of the house

| Rule | Why |
|---|---|
| 2–32 members, 400 expenses per tab | every page and plan stays inside query gas |
| One expense ≤ 10⁹ GNOT, weights 1–1000 | `amount × weight < 10¹⁸`: apportionment cannot overflow int64 |
| Any member records; recorder, payer or creator voids | recording for a friend who is driving is normal; the ledger remembers who wrote it |
| Only the creator adds members or closes; a tab closes only at zero | one person decides who is at the table |
| Names are per-tab and self-chosen | nobody renames anybody else |
| `Pay` capped at min(you owe, they are owed) | the group-chat accidents become rejected transactions |

## Layout

```
taverntab/
  taverntab.gno    state, tabs, expenses, zero-custody Pay, queries
  math.gno         pure integer brain: apportionment + settlement plan
  validate.gno     bech32 checksums, text limits, Markdown escaping
  render.gno       gnoweb pages: tavern, tab, how it works, per-address
  *_test.gno       exact cases, 4,000 property ledgers, 1,178 typos, guards
demo/index.html    offline simulator + gnokey command builder (one file)
01-demo.png, 02-realm-tab.png, 03-realm-home.png
                   demo and realm screenshots, from a real local chain run
```

## Run the tests

Requires the [Gno toolchain](https://docs.gno.land/builders/getting-started/)
(built and tested with **gno v1.8.1**) and its sources for the standard
library:

```bash
git clone --depth 1 --branch v1.8.1 https://github.com/gnolang/gno.git
export GNOROOT=$PWD/gno
cd taverntab && gno test -v .     # 12/12, ~18s (the property tests earn it)
gnodev local .                    # a local chain with the realm loaded
```

Measured on a local chain, end to end: `addpkg` 88.7M gas / 38,604 bytes /
≈4.1 GNOT all-in; `CreateTab` ≈13–18M gas; `AddExpense` ≈5–8M; `Pay` ≈6–9M.
The example flags above (60M wanted) carry normal tabs with room to spare;
raise them for a 400-expense epic.

## What it deliberately does not do, and the next round

No notifications, no social graph, no reputation score, no yield on your
dinner money. Amounts are ugnot today; the obvious next round is **fiat tabs**
(record in rupiah or euros, settle in GNOT at a rate both sides accept — the
ledger maths does not change at all), an Adena-wallet frontend over the same
realm, recurring expenses for rent, and receipt hashes pinned to expenses.
One realm, one job, and a job every group of friends on earth actually has.

## Disclosure

Built in December 2026 for the Gnome Tavern hackathon, **with AI assistance**:
the code, tests and docs were written by Muse, an AI agent, working under the
submitter's direction, then reviewed, property-tested and run end to end on a
local chain before submission. The design, maths and wording are original to
this project; the payment-envelope guard follows the official Gno disperse
demo, and largest-remainder apportionment is a few centuries old. Independent
project — not affiliated with or endorsed by gno.land or DoraHacks.

*Testnet software. The realm never custodies funds, but read it before you
trust it with anything that matters — it is short on purpose.*
