# Trading desk

An on-chain trading desk for microcap tokens: data, scoring, alerts and execution under hard limits.

![Buy confirm: a $20 buy with its price ceiling, impact clip and cap, over the coin's operator record](assets/newdesk-buy.jpg)

The source code is private. This repo shows what it does and how it works.
Every screen here runs on invented data. The confirm box above is drawn over a lightened backdrop so the record shows through; the app itself draws it over a solid one.

## The problem

Microcap DEX tokens move in minutes and are full of lookalike contracts and fake balances.
Public price feeds are often wrong, and dead pools keep quoting a price.
The desk needed signals it could trust, a ledger that matches the chain, and execution that fails safe.

## How it works

Indexers read DEX factory events, swaps, holders and transfers on EVM chains, plus a Solana read path.
Everything lands in SQLite lakes split by purpose, so no writer can starve another.
A rule harness tests each candidate rule against a baseline with a block-bootstrap significance test.
Only rules that pass at two horizons in two weekly runs in a row may raise an act alert.
Execution quotes the chain's own pools and three aggregators in parallel, then takes the best executable answer.
A policy engine caps every trade, holds a daily stop and honors a kill file.
Failed sends are decoded into typed failure classes and retried with a fresh quote.
A Telegram bot posts alert cards and digests, and a terminal client runs sends, swaps and exits over a FastAPI service.

```mermaid
flowchart LR
  A["Chain indexers"] --> B["SQLite lakes"]
  B --> C["Rule harness and scoring"]
  C --> D["Alert cards"]
  C --> E["Policy gate"]
  E --> F["Pool and aggregator quotes"]
  B --> G["Terminal client and API"]
```

## Screens

Watchlist: 25 coins sorted by verdict, with a rugged coin and why:

![Watchlist sorted by verdict](assets/newdesk-watchlist.jpg)

Pool home: positions across two chains, working orders, and the trade bar under its cap:

![Pool home with positions, orders and the trade bar](assets/newdesk-pool-home.jpg)

Sends and bridges: what is in flight, stuck, held, disputed or owed a claim:

![Sends and bridges board](assets/newdesk-sends-bridges.jpg)

## Stack

Python 3.12, SQLite, web3.py, eth-abi, Solana client, FastAPI, Textual, httpx, python-telegram-bot, pytest, launchd.

## Scale

Counted on 2026-12-03.

| | |
| --- | --- |
| Code | 304 Python modules, about 367,000 lines outside tests |
| Tests | 17,951 test functions, plus 753 for the terminal client |
| Commits | 3,868 since 2026-09-03, automated syncs included |
| Revisions shipped | 465 numbered releases |
| Scheduled jobs | 36 launchd jobs |
| Data | 558 SQLite tables across 8 databases |

## What was hard

**Relayed trades hide the trader.**
Wallet apps submit swaps through relayers, so the sender on the transaction is not the person trading.
An attribution pass scores the whole transaction for its real beneficiary, and it learned 54 relayers from the data.

**Write-lock starvation in a shared SQLite file.**
One lane held a write transaction open while idle and locked other writers out for over an hour.
State was split into separate databases with chunked merges, and a CI test now guards which module may write where.

**Fake and dead prices.**
A contract can report a balance it never received, and a dead pool can keep quoting.
Prices are marked dead on low volume, a frozen quote, or thin liquidity, and balances are checked against real transfers.

## Status

Live and in daily use. The latest revision shipped on 2026-11-29.
