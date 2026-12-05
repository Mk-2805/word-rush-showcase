# Word Rush

**A real-time party game for phones: describe the word without saying it, before the timer runs out.**

> **Source code is private.** This repo shows the product: the problem, the decisions behind it and the full [product spec](docs/product-spec.md) I work from. If you're hiring and want to see the code too, [get in touch](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/01-home.jpg" width="180" alt="Home screen with the sticker-style logo">
  <img src="screenshots/02-lobby.jpg" width="180" alt="Game room with room code and teams">
  <img src="screenshots/03-board.jpg" width="180" alt="Up next card and the category board">
  <img src="screenshots/06-bonus-wheel.jpg" width="180" alt="Bonus Wheel landing on Jackpot +3">
</p>

## The problem

Word-describing party games need a box, a board, a card deck and one sand timer passed around the room. Only one team plays at a time, the team in front usually stays in front, and arguments about whether the describer "said part of the word" stop the game.

Everyone at a party already has a phone. The question was how to make a game that's quicker to start, fairer, and louder than the box version.

**Who it's for:** groups of 4 or more in the same room (2 to 6 teams of at least 2), on iPhone or Android.

## What success looks like

| Moment | Target |
| --- | --- |
| Getting started | From opening the app to the first turn in under a minute. Nobody types more than a name and a 4-letter code |
| Between turns | Every phone shows the same board and the next team, so nobody asks "whose go is it?" |
| A phone drops off Wi-Fi | The player comes straight back to where the game is, and one missing phone never freezes the room |

**Not play-tested with groups yet.** The first thing to learn is whether the Bonus Wheel's odds feel right in a real room (see Open questions).

## What I built, and what I left out

**Built:** rooms with 4-letter codes, teams and host settings; the board and turns; a separate view on each phone for its role; turn summaries with strike-outs; the Bonus Wheel; Rush rounds; play again; reconnecting; sounds and vibrations with a mute switch; and 791 words across 5 categories.

**Left out, on purpose:**

- **Accounts and sign-up.** A name and a room code are enough for a game played in one room.
- **Letting the host choose word categories.** It was in the first plan; I left it out to ship a complete game first.

## Key decisions

- **Each phone shows only what its player needs.** The describer sees the word with Got it and Skip. Their teammates see "Guess!" in the team's colour. Other teams see a reminder to listen for rule-breaking. The word is only ever sent to the describer's phone, so nobody can peek.
- **Replace arguing with a button.** After each turn every phone lists the words. The host can strike out a word that broke the rules, and the team moves back a space. A win only counts once the summary closes, so a struck word can take a team back off Finish.
- **Give trailing teams a way back.** Landing on every 7th space spins a Bonus Wheel: move forward, send a rival back, or start a Rush round where every team plays the same word at once. That gives every team a turn at the same time, which is the loudest part of the box game.
- **Slice size should match the label.** The first wheel had equal slices labelled "Small +2" and "Big +3", which made no sense. I rebuilt it so the chance of each result is the size of its slice: Jackpot 11%, Big 39%, Rush 22%, Miss 28%.
- **Allow for real-room Wi-Fi.** If the describer drops, the clock pauses for up to 15 seconds instead of wasting the turn. A "Got it" that arrives up to 0.75 seconds after the buzzer still counts, to allow for network delay.
- **Nothing borrowed.** All 12 sounds are made by the app's own sound script, so there's nothing to license. "Word Rush" is a working name, and the final name must stay clear of existing games' trademarks.

## Results so far

- **Fully playable end to end** on iPhone and Android.
- **23 automated tests** for the game rules, plus type checks across all packages, all passing.
- **Tested without four friends:** I wrote bot players that join a room, take turns, spin the wheel and play Rush rounds, plus a watch mode for viewing a game without playing. The screenshots here were captured that way.

<p>
  <img src="screenshots/04-turn.jpg" width="180" alt="Other teams' view of a turn with the countdown">
  <img src="screenshots/05-turn-summary.jpg" width="180" alt="Turn summary with words got and skipped">
  <img src="screenshots/07-rush-round.jpg" width="180" alt="Rush round result">
  <img src="screenshots/08-winner.jpg" width="180" alt="Winner screen with final scores">
</p>

## Design

I drew six visual directions (Game Show, Tabletop, Pop Sticker, Clean, Candy and a calmer Pop Sticker) and chose **Pop Sticker**: thick black outlines, hard offset shadows and bright colours, so it reads across a room on a phone held at arm's length. Colour tells you your role at a glance: green when you describe, your team's colour when you guess, yellow for a Rush round, pink for the winner. I also designed five versions of the Bonus Wheel before picking the final one.

## Open questions and what's next

1. **Play-test with real groups.** Are 11% jackpots too rare? Does the loud style get tiring over a long game? Some screens (the describer's own view, the host's strike-outs) and every sound still need checking on real phones.
2. **Publish.** The store builds are set up. Still to do: put the game server live, join the Apple and Google developer programmes, test through TestFlight and Play internal testing, and write the store listings.

**Decisions still open**

- [ ] The final name.
- [ ] More words? There are 791 today, about 150 to 165 per category.
- [ ] A limit on how often rooms can be created, before going public.

## How it's built

- **App:** Expo (React Native) in TypeScript, one codebase for iPhone and Android. About 4,500 lines of hand-written TypeScript.
- **Server:** Cloudflare Workers, with one Durable Object per game room, talking to phones over WebSockets. The server is the only source of truth for the board and the clock.
- **One rules engine** in a shared package, used by both the server and the app and tested on its own.

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
