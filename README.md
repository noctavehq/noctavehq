<p align="center"><img src="banner.jpg" alt="Noctave: a night colonnade with one bay per desk under the exchange clock"></p>

<h3 align="center">A night desk for tokenized US stocks. Four settlement contracts for the 135.5 hours a week NYSE is closed, each fixing one thing a closed market breaks.</h3>

<p align="center">
  <a href="https://noctave.org">noctave.org</a> ·
  <a href="https://noctave.org/#ledger">Run the ledger</a> ·
  <a href="https://github.com/noctavehq/noctave">Source</a> ·
  <a href="https://github.com/noctavehq/noctave/blob/main/ENGINE.md">How the engine works</a>
</p>

---

The exchange keeps 32.5 of the 168 hours in a week. Stock tokens on Robinhood Chain keep trading through the other 135.5, but the things a market leans on (an opening print, a lender who answers, a liquidator with a fair price) are asleep. **Noctave** is four contracts that carry those jobs through the night and hand everything back to the next opening print.

| Desk | What it fixes | How |
|---|---|---|
| **Weekend Swap** | Trading on Saturday at a stale Friday close | Fills at the perp mark; both sides lock a margin that settles part of Monday's gap |
| **Recall Relay** | A lender's recall forcing a short to buy in | A capped rate auction finds a replacement lender before anyone is bought in |
| **Freeze Lending** | Fire sales at 2 a.m. on a thin pool | A broken loan is frozen and hedged on a perp, then sold after the open above a floor |
| **Lien Margin** | Bridging shares to use them as margin | Shares stay locked on Robinhood Chain; Elysium gets a conditional claim, not the tokens |

### Where it stands

- Four Solidity contracts, **25 Hardhat tests** pass
- Weekend gap backtest on two years of real daily closes, a five-recall squeeze simulation, and one demo run per desk
- Landing page with a live NYSE clock, a gap calculator on the backtest, and a walkthrough video for each desk: **[noctave.org](https://noctave.org)**
- **Not deployed and not audited.** The contracts run on a local chain with mock tokens. Cross-chain parts trust a bonded relayer with a challenge window, stated in [ENGINE.md](https://github.com/noctavehq/noctave/blob/main/ENGINE.md). Nothing here is an offer or investment advice.

### Logo

| | File |
|---|---|
| <img src="noctave-logo.jpg" width="72"> | `noctave-logo.jpg` (1000×1000) |
| <img src="noctave-mark-brass.png" width="72"> | `noctave-mark-brass.png` (1024×1024, transparent) |
