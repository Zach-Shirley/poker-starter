# Poker Starter

A clean, playable No-Limit Texas Hold'em web app for 2 to 6 seats, against bots or with friends passing one screen. It is also the base that every Foundry poker variant is copied from, so the deck, the hand ranking, the payouts, extra end-of-hand phases and the bots each plug in from one place.

**Play:** https://poker-starter.vercel.app

**Status:** Finished as a starter (December 2026). Plain Hold'em is fully playable, installs as an app and plays offline. Three variants are being built from it next: Joker Hold'em, Communist Poker and Split or Steal. Desktop browser is the target; phones work too.

![The table mid-hand against five bots](docs/table.jpg)

## Features

- **Full No-Limit Hold'em**: blinds, preflop/flop/turn/river betting, minimum raises and the re-open rule, all-ins, main and side pots, uncalled-bet refunds, split pots with odd chips, showdown order and mucking.
- **2 to 6 seats.** Each seat is a human or a bot.
- **Bots at three skill levels** (easy, medium, hard), each with one of six play styles (tight-aggressive, loose-aggressive, tight-passive, calling station, balanced, maniac). Bots decide from their own view of the table only.
- **Vs bots or hot-seat.** With two or more humans, the table hides every hand between turns and shows a "pass the device" screen, so each player sees only their own cards.
- **Blinds that go up** every 10 hands (optional), so games finish. Last player with chips wins.
- **Showdowns highlight the winning five cards** and name the hand. A hand log and a Rules tab sit beside the table.
- **Installable and offline.** A generated service worker precaches the whole build; fonts are bundled. Your game resumes where you left it, even in the middle of a hand.
- Chip stacks for every player and bet, synthesized sound effects, speed settings and a four-color deck option.

## Controls

| Key | Action |
|---|---|
| F | Fold |
| C, K or Space | Check / call |
| R, B or Enter | Bet / raise the selected amount |
| A | All-in |
| 1 / 2 / 3 | Size to ½ pot / ⅔ pot / pot |
| ↑ / ↓ | Raise amount up or down by one big blind |
| N or Enter | Deal the next hand |

## For variant builders

Read **[VARIANT_GUIDE.md](VARIANT_GUIDE.md)**. In short, `src/variant/index.ts` picks the active variant, and a variant can override:

| Plug point | Where | Example |
|---|---|---|
| Deck composition | `rules.deck()` | one wild joker (53 cards) |
| Hand ranking | `rules.ranking` | five of a kind above a royal flush (`src/engine/wild.ts` helps) |
| Pot distribution | `rules.adjustPayouts()` + built-in carry pot | 20% tax on the chip leader, rolled into the next pot |
| End-of-hand decision phases | `rules.decisionPhases` | secret split or steal when two players reach the river |
| Bot hooks | `variant.bots.decide` / `variant.bots.choose` | how bots bet, and how they choose in custom phases |

Working, tested examples of each are in `src/variant/examples.ts`.

## How it's built

- **`src/engine/`**: a pure rules engine. Every function returns a new state; `state.rules` is the variant's plug points. `viewFor(state, playerId)` gives exactly what one player may see (no deck, no hidden cards, secret choices hidden), which is the seam a multiplayer server would use. The engine checks every hook's output and refuses anything that creates or loses chips.
- **`src/bots/`**: Chen-formula preflop play and Monte Carlo equity after the flop, drawn from the variant's deck and scored with its ranking.
- **`src/host/table.ts`**: the local "host" that owns the hand, runs bots, deals streets, carries chips between hands and handles hot-seat screens.
- **`src/ui/`**: React components. The decision-phase panel is generic: a new phase needs no UI code.
- **`vite.config.ts`**: builds with any base path (`--base` or `BASE_PATH`) and writes `sw.js` with every built file precached, so the same build works at `/` and under `/play/<slug>/` in the Foundry Arcade.
- Stack: TypeScript, React 19, Vite, Vitest. No server, no accounts, play chips only.

### Run it locally

```powershell
npm ci
npm run dev        # http://127.0.0.1:5390
npm test
npm run build      # dist/, or: $env:BASE_PATH='/play/poker-starter/'; npm run build
```

## Verification

- **90 automated tests** (`npm test`):
  - Hand evaluator: every category, kickers, wheel straights, best-five selection, and a check against brute force over random hands.
  - Engine: blinds and turn order (6-handed and heads-up), minimum raises and the re-open rule, short all-ins, side pots with several all-ins, uncalled bets, split pots and odd chips, showdown order, and 10,000 random hands checking every invariant.
  - Deck: permutations and a chi-square uniformity check of the shuffle.
  - Bots: 1,500 bot-vs-bot hands with legal moves only, plus equity reference values.
  - Variant hooks: a 53-card joker deck, five of a kind beating a royal flush, a board joker playing differently for each player, the chip-leader tax (whole pot, side pot only, carry into the next hand), all four split-or-steal outcomes including a stack shorter than the pot, a hook that breaks chip conservation being rejected, and 250 bot hands with every hook on at once.
  - Host: a full vs-bots game to the end with chips conserved, hot-seat play never showing a human someone else's cards, and a decision phase run by bots and a human.
- **Browser play-test** (a Sonnet agent driving the live site in headless Chromium, 2026-12-03): 45 full hands against 5 bots over 3 games with the table total checked after every hand; an all-in that made a main pot (2,398) and a side pot (86), with the arithmetic checked against the hand log; hot-seat pass screens hiding every hand (18 over 2 hands); offline reload after the service worker installed. No console errors.
- **Checked by hand:** the Arcade-style build under `/play/poker-starter/` (asset paths, manifest and worker scope).
- **Not tested:** real phones and tablets, iOS install, screen readers, and real people playing hot-seat.

## Known limitations

- No online multiplayer. Hot-seat only; the engine's per-player views are ready for a server.
- Bots are heuristic (preflop formula plus equity against random hands), not solver-based. They don't read opponents' ranges.
- No antes in the setup screen (the engine supports them), no rebuys, no choice timer for decision phases.
- Desktop first. The phone layouts (upright and sideways) were checked in an emulated browser only.

## Story

Zach builds lots of small games under Foundry and wanted several poker variants he'd seen in short videos (wild jokers, a tax on the chip leader, a split-or-steal river). Rather than build each from scratch, this starter is the shared base: one clean Hold'em game whose rules are plug points, copied into a new repo per variant.

It reuses the engine of Zach's [Poker Simulator](https://github.com/Zach-Shirley/poker-simulator) (the pure hand engine, evaluator, deck, bots, chip and card UI), without that project's coaching layer, and adds the variant hooks, hot-seat play, the carry pot and offline install.

## AI assistance and Zach's role

Built with heavy AI assistance: Claude (Anthropic) wrote the code, tests and docs in a Claude Code session, reusing code from the Poker Simulator, which was also AI-built. Zach chose the project and the variants it has to support, set the requirements (seat counts, bots, plug points, offline install, Arcade hosting, publication standard) and the visual direction. AI agents ran the browser play-tests.

## Attribution

- Fonts: [Inter](https://rsms.me/inter/) and [Unbounded](https://github.com/googlefonts/unbounded), both SIL Open Font License 1.1, bundled via Fontsource.
- Card faces, chips, icon and sounds are drawn or synthesized in code; no third-party art or audio.

## License

No license. All rights reserved; source is public to read.
