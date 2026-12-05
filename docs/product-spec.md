# Word Rush: product spec

*This is the working spec I keep while building Word Rush. It is shared as written, open decisions and known issues included. Last updated 3 December 2026. Screenshots of the built game are in the [README](../README.md).*

## Overview

Word Rush is a team word-describing party game where every player uses their own phone. It is playable end to end today; the only step left is publishing to the App Store and Google Play.

A describer sees a word on their phone and talks around it without saying it; their teammates shout guesses. Each word guessed moves the team one space along a shared board, and the first team to reach Finish wins. A Bonus Wheel and a Rush round add swings.

**Who it's for:** groups of 4 or more in the same room (2–6 teams of at least 2), on iPhone or Android.

**How it's built:** one Expo (React Native) app for both platforms, talking over a WebSocket to a game server on Cloudflare (one Durable Object per room). The server runs the rules and the timer; phones only show what it sends, and only the describer's phone ever receives the word.

| Feature | Status |
| --- | --- |
| Rooms and lobby | Built |
| Board and turns | Built |
| Describing turn | Built |
| Turn summary and strike-outs | Built |
| Bonus Wheel (W5 jackpot wheel) | Built 2026-12-02 |
| Rush round | Built |
| Winning and play again | Built |
| Reconnecting | Built |
| Pop Sticker visual design | Built 2026-12-02 |
| Sounds and haptics | Built; not yet heard on a real phone |
| Store release | Not started (needs Apple and Google developer accounts) |

The game ships with 791 words in 5 categories.

## Rooms and lobby

**The problem.** The board game needs one box and one timer passed around. With phones, everyone has to end up in the same game quickly, on the right team, without accounts or sign-ups.

**Goal.** A group gets from opening the app to the first turn in under a minute, with nobody typing more than a name and a 4-letter code.

**Solution.**

- **Home:** type your name (remembered on the phone), then **Create game** or enter a 4-letter room code and **Join**.
- **Lobby:** the room code is shown big so others can join. Players tap a team to join it; the creator is the host.
- **Teams:** 2 to start, up to 6, each needing at least 2 players. The host can add, rename and remove teams and move players.
- **Settings (host):** turn length 30, 45 or 60 seconds (default 30); skips per turn 0–3 or unlimited (default 2); board Short 30, Standard 42 or Long 54 spaces (default Standard).
- **Start game** stays disabled, with the reason shown, until every team has 2 players.
- Rooms delete themselves after 6 hours with no activity.

**Design.** Home and lobby in the Pop Sticker style: the sticker logo, team cards in each team's colour with a YOU tag, and settings as black-when-picked chips.

- [ ] Let the host choose which word categories are in play (in the original plan, not built)

## The board and taking turns

**The problem.** Players need to see at a glance who is winning, whose turn it is, who describes, and what kind of words are coming.

**Goal.** Between turns, every phone shows the same board and the next team, with no one asking "whose go is it?".

**Solution.**

- The board snakes over 6 columns. Spaces cycle Things, Nature, Actions, Places, People, Wildcard (any category); Start and Finish are black.
- Every 7th space (7, 14, 21, 28, 35 on the standard board) has a star and triggers the Bonus Wheel.
- Teams play in order; within a team the describer rotates so everyone gets a go.
- The space a team stands on sets the category for its whole turn.
- **Up next** names the team, the describer and the category; the describer taps Start when ready.
- The scoreboard shows each team's space and a progress bar.

**Design.** The Up next screen with the board below it; team tokens are coloured dots with black rings.

## Describing turn

**The problem.** Only the describer may see the word, everyone must share one fair timer, and nobody should be able to peek by inspecting the app.

**Goal.** Each phone shows the right view for its role, the timer agrees across phones, and the word never leaves the server except to the describer.

**Solution.**

| Who | What their phone shows | Screen colour |
| --- | --- | --- |
| Describer | The word on a tilted card, category, timer, **Got it** and **Skip** (skips left shown) | Green |
| Their teammates | "Guess!", who is describing, timer, live count of words got | Their team's colour |
| Other teams | Who is describing, timer, count, a reminder to listen for rule-breaking | Cream |

- The server runs the clock; phones correct for their own clock drift, so timers match.
- A "Got it" that arrives up to 0.75 seconds after time runs out still counts, to allow for network delay.
- The last 5 seconds tick, and the timer turns pink.
- When time is up the team moves one space per word got.

**Design.** The three views during one turn. The describer's own view (green) has not been captured on screen yet, because the simulator can't tap.

## Turn summary and strike-outs

**The problem.** In the board game, other teams call out a describer who says part of the word or a rhyme. On phones the word has already counted by the time anyone objects.

**Goal.** The room can take back a word that broke the rules, without arguing over the app, and a struck word can't hand out a win.

**Solution.**

- After each turn, every phone lists the words got and skipped, and how many spaces the team moved.
- The host taps a word to strike it out: the team moves back 1 space. Tapping it again restores it.
- The host or that turn's describer presses Next team.
- A win only counts once the summary closes, so a struck word can take a team back off Finish.
- If the turn ended on a star space, Next goes to the Bonus Wheel instead.

**Design.** The summary card in the team's colour, with the words as a list.

## Bonus Wheel

**The problem.** A race where each team moves one space per word gets predictable: the team in front usually stays in front. The board game's spinner adds luck and lets trailing teams fight back.

**Goal.** Landing on a star space feels like an event, every phone sees the same spin, and harder-to-hit results pay more.

**Solution.** Ending a turn on a star space (every 7th) gives that turn's describer a spin. The server picks a random point on the wheel, so each result's chance equals the size of its slices, and every phone animates to that same point.

| Slice | Size (2 slices each) | Chance | What happens |
| --- | --- | --- | --- |
| Jackpot (thin, gold stripes) | 20° | 11% | Move forward 3, or send a rival back 3 |
| Big (wide, blue) | 70° | 39% | Move forward 2, or send a rival back 2 |
| Rush (pink) | 40° | 22% | Starts a Rush round |
| Miss (white) | 50° | 28% | Nothing happens |

- A team sent back never goes behind Start.
- Moving forward can win the game; landing on another star from the wheel doesn't spin again.
- Labels turn against the spin so they always read upright.
- Rim bulbs chase while it spins and flash on a jackpot.
- Sounds: a whoosh, a click per peg, then a fanfare (jackpot), ding (+2), siren (Rush) or sad trombone (Miss).

**Design.** I drew five wheels (W1 Sticker pie, W2 Game show, W3 Fan dial, W4 Jackpot, W5 Jackpot with the game-show rim) and chose W5. The first built wheel had equal slices, with Small +2 and Big +3; it was replaced because "small" and "big" should describe slice size.

- [ ] Are 11% jackpots too rare? Play-test and adjust slice sizes if so.
- [ ] Listen to the new wheel sounds on a real phone

## Rush round

**The problem.** Most of the game, only one team is playing at a time. The board game's "all play" moments are the loudest and most fun.

**Goal.** A short burst where every team plays at once for the same prize.

**Solution.**

- Triggered by the wheel's Rush slice; the spinner (or host) starts it.
- Each team's next describer gets the same word at the same moment; nobody else's phone receives it.
- 30 seconds. The first describer to tap **Got it first!** wins 2 spaces for their team; later taps are refused.
- If nobody gets it, nobody moves. Afterwards every phone shows the word and the winner.

**Design.** A yellow screen with a tilted pink Rush round tag, the timer, and a list of who is describing for each team.

## Winning and play again

**The problem.** The game needs a clear end, and the group usually wants another go straight away.

**Goal.** A winner screen worth cheering at, and a rematch in one tap.

**Solution.**

- The first team to reach or pass Finish wins, once its turn summary (or wheel/Rush result) closes.
- Every phone turns pink with a trophy, the winning team and the final standings.
- **Play again** keeps the same room, teams and settings and resets the board.

**Design.** The pink winner screen with the ranked scoreboard.

## Reconnecting and dropped players

**The problem.** At a party, phones lock, apps get switched away from and Wi-Fi drops. A game that breaks when one phone disconnects is unplayable.

**Goal.** A player who drops comes straight back to where the game is, and one missing phone never freezes the room.

**Solution.**

- Each phone makes a random player ID on first launch and keeps it, so rejoining puts the player back on their team.
- A yellow banner says "Connection lost. Reconnecting…" while the app retries.
- If the describer drops mid-turn, the clock pauses for up to 15 seconds, then the turn ends with the words got so far.
- If the host leaves, another player becomes host; if a describer leaves, the next teammate takes over.
- The screen stays awake during a game.

**Design.** No dedicated screen beyond the banner and the paused timer; the paused view has not been captured yet.

## Visual design: Pop Sticker

**The problem.** The first build was a plain, functional look. A party game needs to feel loud and fun on a phone held at arm's length.

**Goal.** One bold style used on every screen, readable across a room, with colour telling you your role at a glance.

**Solution.** Five directions were drawn (A Game Show, B Tabletop, C Pop Sticker, D Clean, E Candy), plus C2, a calmer C. **C Pop Sticker was chosen** and built on 2026-12-02.

- Thick 3px black outlines with hard 5px offset shadows; buttons press down into their shadow.
- Archivo Black headings, Space Grotesk text.
- Cream screens, with full-colour screens for big moments: green when you describe, your team's colour when you guess, yellow for a live Rush round, pink for the winner.
- Drawn icons (trophy, speaker, star), no emoji.

- [ ] Redo the app icon in the Pop Sticker style (it is still the earlier orange speech bubble)
- [ ] Check whether the loud style gets tiring over a long game

## Sounds and haptics

**The problem.** In a noisy room people aren't watching their screens all the time, so they miss the clock running out or the wheel landing.

**Goal.** Key moments can be heard and felt, and anyone can mute their own phone.

**Solution.** 12 short sounds, each paired with a vibration, all made by the app's own sound script (so there is nothing to license).

| Moment | Sound |
| --- | --- |
| Turn or Rush starts | two rising notes |
| Word got / skipped | quick rising blip / low blip |
| Last 5 seconds / time up | ticks / buzzer |
| Wheel spins / peg passes | whoosh / click |
| Wheel lands | jackpot fanfare, ding (+2), siren (Rush), sad trombone (Miss) |
| Game won | rising arpeggio |

A speaker button in the room header mutes sound on that phone and is remembered; vibrations stay on.

- [ ] Listen to every sound on a real phone (none heard on a device yet)

## Testing tools: watch mode and bots

**The problem.** A full game needs at least 4 phones, and testing alone with one device can't get past the lobby.

**Goal.** One person can run and watch a whole game on one computer.

**Solution.**

- **Bots:** a script adds computer players to a room. They join teams, describe (tapping Got it every few seconds), spin and choose on the wheel, play Rush rounds and press Next.
- Options: start the game with a bot host, play fast (a word every 1–2 seconds), use the short board, or stop on star spaces to force wheel spins.
- **Watch mode:** opening a room link in watch mode shows the game without joining a team.
- **Checks:** 23 automated rule tests, plus typecheck and lint, all passing on 2026-12-02.

## Release: what's left, open decisions, known issues

The game is feature-complete for a first release; publishing is deliberately on hold until the look is settled.

**To release**

- [ ] Put the game server live on Cloudflare (it only runs on the Mac today)
- [ ] Join the Apple Developer Program and Google Play Console (only needed now, at release)
- [ ] Build with EAS and test through TestFlight and Play internal testing
- [ ] Store listings, screenshots and privacy notes

**Open decisions**

- [ ] Final name: "Word Rush" is a working name; the "Articulate" trademark must not be used
- [ ] Add more words? There are 791 today, about 150–165 per category
- [ ] Rate-limit room creation before going public

**Known issues**

- Screens not yet seen on a device: the describer's own view, the host's strike-out taps, the wheel's choice buttons and the paused timer (they need taps the simulator tests can't make).
- No sound or vibration has been checked on a real phone.
- The board's alternating colours can look stripy on the long board.
