# Craps project

A craps game. `engine.js` is the rules engine (pure JavaScript, no DOM). `index.html` is the table UI that uses it.
Goal: a practice table modeled on crapsee.com.

## Commands
- Run tests: `npm test` (uses Node's built-in test runner, no dependencies)
- Run the game: open `index.html` in a browser

## Rules for working here
- Keep game logic in `engine.js`. It must never touch the DOM. UI code stays in `index.html`.
- Every bet or payout change needs a unit test in `test/engine.test.js`. Work out the expected number by hand first, then write the test.
- Run `npm test` before every commit. Do not commit with failing tests.
- Make small changes and commit after each one that works, with a clear message.
- For anything larger than one bet type, explain the plan and wait for approval before writing code.
- Plain JavaScript, no frameworks or build step unless I ask for one.

## Rules already built (see tests for exact payouts)
- Pass / Don't pass (12 is a push), free odds up to 2x (`maxOdds`).
- Come / Don't come travel to their number on the next roll; odds on them are off on a come-out roll.
- Place pays 9:5 (4,10), 7:5 (5,9), 7:6 (6,8). Buy (4,5,9,10) pays true odds minus 5% of the bet on a win. Lay pays inverse true odds minus 5% of the win. Place/buy/lay are off on a come-out roll and stay up after a win.
- Seven-out resets the shooter.

- Field pays 1:1 on 3,4,9,10,11 and 2:1 on 2 and 12 (options `field2Pays`, `field12Pays`).
- One-roll props: Any seven 4:1, Any craps 7:1, Aces (2) 30:1, Boxcars (12) 30:1, Ace-deuce (3) 15:1, Yo (11) 15:1.
- Hardways: hard 4/10 pay 7:1, hard 6/8 pay 9:1; lose on the easy way or a 7; stay up after a win; work on the come-out by default (`hardwaysWorkOnComeout`).
- `roll()` returns the dice and total, and the roller supplies both dice, so bets can depend on exact dice.

- Stats (`g.stats`, `g.srr()`, `g.sor()`, `g.net()`, `g.shooterNet()`, `g.equity()`): shooters, rolls, roll distribution, roll log with per-roll net. "Bankroll" = rack + money on the table; NET = bankroll minus starting bankroll; the "Shooter" figure holds the last shooter's result until the next shooter rolls.
- Shooter summary (`g.stats.shooterLog`): per shooter P = points made, R = rolls, net. Bets placed after a seven-out do not change the last shooter's net (confirmed on Crapsee).
- Chips larger than the rack are hidden in the UI (as on Crapsee).
- SRR = rolls / sevens (matches Crapsee). SOR = rolls made while a point was on / seven-outs (come-out rolls do not count, so a come-out 7 leaves SOR alone). Verified on 8 Crapsee readings across two shooters. SRR counts every roll and every 7, including a come-out 7.

- Across / Inside / Outside / Field tallies (`g.tally(name)`): group hits minus expected hits, where expected = round-half-up(rolls x ways/36). Groups: across 4,5,6,8,9,10 (24 ways); inside 5,6,8,9 (18); outside 4,5,9,10 (14); field 2,3,4,9,10,11,12 (16). All rolls count, 7s included. Verified against 10 Crapsee rolls plus an earlier 2-roll run. They are session totals: they do NOT reset for a new shooter (verified through roll 19).
- A seven-out clears the whole table: lay bets that win are paid and their stakes returned, anything else is gone (Crapsee showed My Bets 0 after the seven-out). Crapsee also flips its "Bets" and "Hardways" switches to OFF at that point; the engine and the page do the same (the switches were built in v0.11, and each bet got its own ON / OFF state in v0.15).
- `test/crapsee-run.test.js` replays a real 19-roll, two-shooter Crapsee session (every roll net, My Bets, the four tallies, SRR, SOR, shooter nets, final bankroll 552.83). Keep it passing.
- Point made (confirmed by the player on Crapsee): the pass line bet is paid 1:1 and stays up; the pass odds are paid at true odds and come down.
- A winning pass line bet is paid and stays up (a come-out 7 left the $5 on the line). It is lost on the next seven-out like any other bet. `g.reduce(type, amt, num)` takes chips off a bet (UI: Shift+click reduces by the selected chip, to zero at most, stake returned); `g.remove` takes the whole bet down. Contract bets cannot be reduced: the pass line once a point is set, and come bets traveled to a number (their odds can be). Waiting come, don\'t pass, don\'t come (even traveled), odds, place, buy, lay, hardways, field and props can.
- **ON / OFF bets (v0.15, from three Crapsee screenshots):** a place, buy, hardway or lay bet placed on a come-out roll is ON (labelled 'ON' under its chip) and works on the next roll: place 9 won +7.00 on a come-out 9. Bets placed during a point are ON too. When a point is set every bet is ON, the labels go away, and the Bets and Hardways switches go ON. When the point is made, place, buy and hardway bets carried over become OFF (label 'OFF', no action) and both switches go OFF; **lay bets stay ON**. Adding chips to an existing OFF bet leaves it OFF. A new bet placed in a point while its switch is OFF is OFF. The switches start ON; pressing one sets every bet of that kind (Bets = place and buy, Hardways = hard) ON or OFF; lay is not controlled by a switch. A seven-out clears the table and turns both switches OFF. Engine: `g.off.place|buy|hard[number] = true` marks an OFF bet; options `placeOffOnComeout` (default true) and `hardwaysWorkOnComeout` (default false) now only decide whether carried-over bets go OFF after a made point.
- UI (`index.html`, v0.11): a Crapsee-style table. Chips are drawn on the bet spots (colour by size), numbered cells hold DC bet/odds, LAY, the number band with the point puck, come bet/odds, PLACE/BUY. Props and hardways panel, Come/Field/Don\'t Pass/Pass Line on the right, dice-face roll history and a Shooter tab (P, R, net) in the side panel, Bets and Hardways switches (`g.switches`, `g.setSwitch`), Outside/Inside/Across place buttons, Down, New game. Not built: Repeat, Undo, 6 & 8, Increase/Decrease, the locks.
- Stay-up rules (v0.12, from the player): don't pass stays up after a come-out 2, 3 (paid) and 12 (push, nothing moves). A waiting don't come bet stays up after 2, 3 (paid) and 12 (push); it comes down on 7 or 11. A waiting come bet stays up after an 11 (paid); it comes down on 2, 3, 12. Odds exist only while a point is on, so there are none to carry through a come-out roll.
- Come-bet auto-replace (v0.12, option `autoReplaceCome`, default on): when a come bet on a number is paid and an equal-sized waiting come bet travels to that same number on the same roll, the engine puts the first bet's odds back on the new bet and puts a new waiting come bet down (all taken from the rack), so only the winnings change. Example: $25 come with $25 odds on the 6 and a $25 come waiting; a 6 rolls; the player is paid and the table looks the same. A different amount means nothing is replaced. This explains rolls 9 and 13 of the recorded session, so the replay no longer places those bets by hand. Confirmed by the player: ONLY come bets are replaced; don't come bets never are. A don't pass bet also stays up, unchanged, after a come-out 12.
- UI changes in v0.13 (from the player): the selected chip has a solid yellow border and glow; after Roll a black window with two big dice and the stickman call (e.g. "Fever five, no field five" for a 5) shows for 2 seconds; `.die` and `.spot` use the player's own CSS (45px fantasy dice, 18px spot text); the Don't Come Bar's OFF puck is a black circle with white text and a solid white border, placed above the Don't Come Bar lettering. It has its own class (`offpuck`); its `visibility` is set to visible while no point is set and hidden once a point is established. (v0.13 first reused the ON puck class, which is hidden by default, so it never showed.) The calls in `CALLS` are standard stickman calls; only the 5 was in the player's screenshot.
- UI edits made by the player directly in `index.html` (kept as written): a header box with 'Welcome to Bubble Craps!', a row of six dice faces and the NET figure; dice faces beside the Don't Come Bar and Don't Pass Bar names; the odds text on both sides of SEVEN and ANY CRAPS; the FIELD row restyled with circles around 2 and 12 and 'Pays Double'; and new stickman calls (`CALLS`: Four Easy, Fever five, Six Easy, Eight Easy, Ten Easy; hard ways still say Hard four, Hard six and so on). The player's copy had `engine.js` pasted inline; the repo keeps `<script src='engine.js'>` so there is one copy of the engine (the pasted copy was identical).
- Rolls tab dots (v0.14, from the player's Crapsee screenshot): each roll row starts with a white dot if the puck was ON (a point was set) when the roll was made and a black dot if it was OFF. The engine records this as `puck` on every log row (`puck: inPoint`, the phase at the start of the roll), so the point-setting roll and every come-out roll are black, and the rolls after it up to and including the seven-out or the point being made are white.
- More UI edits by the player (v0.14.1): Rolls-tab totals are coloured like Crapsee: red = a come-out craps (2, 3, 12) or a seven-out; green = a come-out 7 or 11, or a point being made; blue = the roll that set the point; white = anything else. The engine log rows carry `puck` (ON when the roll started) and `point` (the point after the roll, 0 if none) for this. Buttons (latest layout): the full-width green 'NEW Game' button lives in the first header box (under Min, Max, Odds); Outside, Inside and Across form one group; Roll is the round button; Down is a red button in its own group after Roll. The tray's closing div is back, so the message line sits under the table again.
- Seven-out colour fix: the player's version built the class name 'sg' (red and green classes glued together) for a seven-out, which matched no CSS and showed white; the green test now excludes a 7 so a seven-out is red, as in the Crapsee screenshot.
- Chip look (v0.15.1, from the player): lay bets always carry a gold 'LAY' badge (dark brown, letter-spaced, `z-index:2` so the number band below cannot cover it) instead of an ON label, on a come-out and during a point. The $1 chip is grey: `.c1{background:#c1c1c1}` with the digit in the default white.
- Images (v0.15.3, from the player): the header's first box shows `rolling-dice1.png` (70px wide, alt 'Rolling Dice') above 'Welcome to Bubble Craps!' and the NET figure. `rolling-dice1.png` and `rolling-dice.ico` live in the repo root next to `index.html` (the page refers to the png by that plain name, so keep them together). The .ico is not linked from the page yet (a favicon would need `<link rel='icon' href='rolling-dice.ico'>`). When the page is built as a single self-contained file (for sharing or hosting), the png is embedded as a data URI.
- Crapsee behaviors confirmed from screenshots: winnings are truncated to the cent (place 6 $1 pays 1.16); winning one-roll bets (field, props) are paid and stay up, losing ones come down; winning come bets are paid and come down, and the waiting come bet moves to that number on the same roll; hard 4 won twice and stayed up; DC and its lay odds lose together when the number repeats.

## Not built yet
1. General hop bets (any specific dice combination).
2. Repeat button (re-place the last set of bets).
3. Undo button.
4. The '6 & 8' control (what it does on Crapsee is not yet known).
5. The Increase / Decrease toggles (behavior not yet known).
6. The lock icons next to Hardways, '6 & 8' and Bets (behavior not yet known).
