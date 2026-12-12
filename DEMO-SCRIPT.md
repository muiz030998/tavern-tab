# Tavern Tab — silent demo video script (≤ 3 minutes, no voice, no face)

Screen recording with large caption cards. Record at 1080p, browser zoom
110–125%, cursor visible, notifications off. Every number below is real and
already on the demo ledger — nothing is staged for the camera. Music optional
(royalty-free tavern folk, low volume); captions carry the story.

**Before recording:** realm live on Onyx with the seeded ledger (tab #1 open
with 2 payments remaining, tab #2 settled and closed), `demo/index.html` open
in a second tab, terminal with `gnokey` ready and the Pay command for Ari's
line prepared but not yet run.

| Time | On screen | Caption (exact text) |
|---|---|---|
| 0:00–0:08 | Title card over the demo header | **Tavern Tab** — group bills, split exactly, settled in n−1 payments. One Gno realm. No custody. No spreadsheet. |
| 0:08–0:20 | Realm home on gnoweb (live Onyx URL visible), slow scroll | This is live on the Onyx testnet. Two tabs, ten expenses, 316.000004 GNOT split — yes, the 0.000004 matters. |
| 0:20–0:40 | Tab #1: balances table, then the settlement plan | Four friends, a hackathon weekend. 8 expenses became 21 "you owe me" facts. The realm nets them into **2 payments**, exact to the ugnot. |
| 0:40–0:55 | Ledger rows: villa (×2 share), taxi 3.000001, voided duplicate | Weighted shares. A subset taxi with one ugnot of surge pricing — 1.000001 / 1 / 1, never lost. And the duplicate dinner, voided but still visible. A ledger you can silently rewrite is a spreadsheet. |
| 0:55–1:15 | Simulator: add "Celebration dinner" 21.000001, weighted, watch balances + plan recompute | Largest-remainder apportionment — the method parliaments use for seats. 100 ugnot three ways is 34/33/33, never 33/33/33 and a shrug. |
| 1:15–1:30 | Simulator: try to overpay is impossible — show Pay button + exact gnokey command card | Every action prints the real transaction. On-chain, overpaying, double-paying or paying the wrong person is a rejected transaction, not an awkward conversation. |
| 1:30–1:55 | Terminal: run the real `Pay` for Ari's line on Onyx; show OK!, gas, tx hash | Real coins, testnet, now. The realm forwards them to Bimo in the same transaction and writes the payment into the ledger. It never holds a balance — there is no escrow to drain. |
| 1:55–2:10 | Refresh tab #1 on gnoweb: one payment left, payment listed | The plan is always current, because balances are derived from the ledger, never cached. |
| 2:10–2:25 | Tab #2 closed; `how` page honesty note; tests in terminal (`gno test` summary) | The globally smallest number of payments is NP-hard, so we promise what tests verify: n−1, exact, deterministic. 4,000 property ledgers. 1,178 address typos, all rejected by checksum. |
| 2:25–2:40 | Source tab on gnoweb: four files; demo settled state (🍻) | Four files, standard library only, no admin key, no fee, no token. Read it in an afternoon — on Gno, that's the point. **Tavern Tab. Split exactly. Settle like friends.** |

**End card (3 s):** realm URL · repo URL · "Built with AI assistance,
disclosed in the README."

Notes for the editor: keep the Onyx URL and tx hash readable (pause, don't
zoom-cut); captions bottom-third, high contrast, ≥2.5 s each; no personal
data on screen (testnet keys are disposable, but passwords and home
directories stay off camera); if the live Pay is skipped, replace 1:30–2:10
with the simulator Pay and say so in the caption — never present a simulation
as a transaction.
