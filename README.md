# Word Rush

**A real-time multiplayer party game for phones: describe the word without saying it, before the timer runs out.**

Everyone plays on their own phone (iPhone or Android) and joins a room with a 4-letter code. Teams race around a board of category spaces, with a Bonus Wheel and head-to-head Rush rounds along the way.

> **Source code is private.** This repo shows what the game does and how it's built. If you're hiring and want to look at the code, [contact me](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/01-home.jpg" width="180" alt="Home screen with the sticker-style logo">
  <img src="screenshots/02-lobby.jpg" width="180" alt="Game room with room code and teams">
  <img src="screenshots/03-board.jpg" width="180" alt="Up next card and the category board">
  <img src="screenshots/06-bonus-wheel.jpg" width="180" alt="Bonus Wheel landing on Jackpot +3">
</p>

## At a glance

| | |
|---|---|
| **App** | Expo (React Native) for iPhone and Android, in TypeScript |
| **Server** | Cloudflare Workers, with one Durable Object per game room, talking to phones over WebSockets |
| **Shared code** | One rules engine used by both the server and the app |
| **Size** | About 4,500 lines of hand-written TypeScript, and 791 words across 5 categories |
| **Tests** | 23 rules-engine tests, plus type checks across all packages |
| **Status** | Fully playable. App Store and Google Play release prepared. |

## How a game works

1. The host creates a room and shares the 4-letter code. Everyone joins on their own phone and picks a team (2–6 teams).
2. On each turn, only the describer's phone shows the word, with **Got it** and **Skip**. Everyone else sees the timer.
3. Each word guessed moves the team forward on the board. Spaces show the next category: Things, Nature, Actions, Places, People or Wild.
4. Land on a ⭐ and spin the **Bonus Wheel**: move forward, send a rival back, or trigger a **Rush round**, where every team's describer gets the same word and the first team to guess it wins 2 spaces.
5. The first team to the finish wins.

<p>
  <img src="screenshots/04-turn.jpg" width="180" alt="Other teams' view of a turn with the countdown">
  <img src="screenshots/05-turn-summary.jpg" width="180" alt="Turn summary with words got and skipped">
  <img src="screenshots/07-rush-round.jpg" width="180" alt="Rush round result">
  <img src="screenshots/08-winner.jpg" width="180" alt="Winner screen with final scores">
</p>

## Engineering highlights

- **The server is the single source of truth.** Each room is a Cloudflare Durable Object that holds the game state and sends updates to every phone over WebSockets, so all players always see the same board.
- **One rules engine, used in two places.** Game rules live in a shared TypeScript package used by both the server and the app, and they are unit-tested on their own.
- **Built for real rooms with patchy Wi-Fi.** If the describer loses connection, the clock pauses for 15 seconds instead of wasting the turn.
- **Testing without four friends.** I wrote bot players that join a room, take turns, spin the wheel and play Rush rounds, plus a watch mode for viewing a game without playing. This is also how the screenshots here were captured.
- **Fair play.** The host can strike out words that broke the rules, and only the describer's phone ever receives the word.

## Design

I mocked up six visual directions and chose **"Pop Sticker"**: thick black outlines, hard offset shadows and bright colours, so it reads well across a room. I also designed five versions of the Bonus Wheel before picking the final one. Sounds and haptics are built in, with a mute switch.

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
