# Blitz Breaker / Gridiron Rush

A small browser-based arcade football project built as a series of standalone HTML prototypes.

Live site:

- [https://football.macworks.dev/](https://football.macworks.dev/) (Cloudflare)
- [https://nickyfoto.github.io/football/](https://nickyfoto.github.io/football/) (GitHub Pages)

## Project files

- `football.html`: original Gridiron Rush prototype
- `football_v2.html`: second iteration
- `football_v3.html`: third iteration
- `football_v4.html`: fourth iteration, titled Blitz Breaker
- `football_v5.html`: fifth iteration (single player)
- `football_v6.html`: Blitz Breaker Online (Blue vs Red, two-player online play, plus solo)
- `football_v7.html`: Blitz Breaker 2026 (NFL rosters, play-calling, 3D camera; 1P vs AI, 2P coach mode and online play)
- `football_v8.html`: latest version, Blitz Breaker 2026 Sim Edition (all 32 NFL teams, realistic football simulation, see below)
- `index.html`: GitHub Pages entry point that redirects to the latest version
- `SwiftStudentChallenge/`: Swift Student Challenge app playgrounds — **HandsOn** (CPR coach, recommended) and **Rattle** (blind football by ear). See its README; draft submission answers are in `SwiftStudentChallenge/SUBMISSION_ANSWERS.md`.

## What's realistic in v8

- **Full 11-on-11 every snap.** All 22 players stay on the field for the whole play: receivers keep blocking after a catch, the QB stays put after a handoff, and an interception or punt return turns the defense into blockers mid-play.
- **Momentum.** Players speed up, plant and cut instead of moving at a fixed speed. Top speed and acceleration depend on position, with a few stars faster than normal.
- **Real routes and passing.** Slants, outs, curls, digs, posts, seams and drags are run as real route trees. The QB throws to where the route is going; the ball flies in an arc, is less accurate deep and under pressure, and catches can be contested, dropped or intercepted.
- **Playbooks.** 26 offensive plays and 16 defensive calls, each on its own key (1-0, then R, Y, U, I, O, P, G, H, J, K, L, Z, V, B, N, M). Runs: Inside Zone, Outside Zone, Outside Toss, Power, Counter, Quick Dive, HB Draw, QB Sneak, QB Draw. Passes: Quick Slants, Speed Outs, Stick, Curl Flats, Bubble Screen, RB Screen, Drags & Dig, Shallow Cross, Levels, Smash, Flood, Y Cross, Dagger, RB Wheel, Four Verts, PA Post, PA Bootleg. Defense: Cover 0, Cover 1, Cover 1 Robber, 2-Man Under, Tampa 2, Cover 3, Cover 4, Cover 6, Prevent, Fire Zone, Six-Man Blitz, Corner Blitz, Safety Blitz, QB Spy, Run Stuff, Goal Line. The CPU calls all of them by down, distance, field position and clock.
- **Player ratings matter at every position.** Route running, catching and contested catches for receivers; accuracy, reads and pocket feel for quarterbacks; tackle-breaking, jukes and yards after contact for backs; block and pass-rush matchups on the line; and how early zone defenders read a route.
- **Team ratings (OVR on the team cards).** Half 2026 form, half roster talent computed from the starters' player ratings (QB weighted most, then secondary, pass rush, line and receivers). They matter on the field too: coaching and execution lift every player on a 90-rated team about two rating points and drag a 72-rated team down about as much, so a top team beats a bottom one by about 12-13 points on average. Season mode's simulated games use them as well.
- **CPU coaching and clock management.** 3rd and 4th downs are called like the NFL: mostly runs on 3rd-and-1, mostly passes beyond the sticks on 3rd-and-long. A trailing team goes no-huddle late (earlier when it needs more than one score), throws to the sideline, has its ball carriers get out of bounds, saves its timeouts for the last minute and spikes the ball once they're gone; a trailing defense uses its timeouts to get the ball back. Protecting a lead, the CPU runs, stays in bounds and takes a knee once the clock can be run out. On 4th down it goes for it on short yardage, kicks in range and never punts inside the opponent's 35.
- **Broadcast touches.** The play-by-play bar adds a commentator's call on the big moments (touchdowns, picks, fumbles, sacks, stuffs, long gains, third-down conversions, drops, long or missed kicks, fourth-down stops), and touchdowns of 10+ yards, returns, takeaways and 25+ yard gains get a slow-motion instant replay before the next play ([SPACE] skips it; not in online games).
- **Kicking meter.** When you kick (offline), a needle sweeps a bar: stop it in the green for a field goal (the zone shrinks with distance, the needle speeds up in wind; miss it and the kick sails wide that way, or comes up short on a long one), or near the middle for a big punt (the ends shank it).
- **Every play has a counter.** Plays fall into families (inside runs, outside runs, draws, sneaks, QB runs, quick, intermediate and deep passes, play-action, screens) and each defensive call is strong against some and weak against others: run stuff smothers inside runs but gets burned by play-action, blitzes get home on deep drops but die against screens and quick throws, two-high shells take away deep shots but give up the run, and so on. The right call means more penetration and tackles for loss, faster run reads, a quicker rush, tighter coverage and more contested catches; the wrong one, the reverse. Play cards show what each play beats (▲) and what each call stops, the play-call title adds its weaknesses, the commentator notes a great or a bad call, and the CPU coordinator learns which families you keep calling and counters them.
- **Realistic run game.** About 9% of runs are tackles for loss (a back met in the backfield goes down where he's hit), about 20% go for no gain or a loss, most land between 1 and 9 yards, and about 10% go for 10 or more: a back who gets through the hole at speed makes linebackers miss and falls forward for extra yards, deep safeties keep their depth and fit from behind the play, the pursuit takes angles and runs a long run down (most end around 12-20 yards rather than in the end zone, 20+ is about 3%), and every tackle already broken costs momentum. When you steer the runner, pushing upfield follows the play's path to the hole behind the line and the open lane after it. On a draw the line sells pass protection before blocking for the back, the quarterback hands off early if a free rusher is coming, and the back bends it away from an unblocked man.
- **Pre-snap adjustments.** On a pass play, A/S/D/W/E cycles a receiver's route (go, slant, quick out, curl, drag, block); on defense, B sends the defender you control on a blitz.
- **Clock plays for you.** In the two-minute drill a SPIKE button ([.]) stops the clock; protecting a late lead, or to run out the half, KNEEL ([,]) takes a knee.
- **Field goals on any down.** Late in a half (last two minutes), the offense can send the kicker out before the snap on 1st, 2nd or 3rd down (FIELD GOAL button or Enter). With the clock running, the unit takes about 8 seconds to get the kick off, so use a timeout if time is short. The CPU does this itself when the half is about to run out and three points tie or win it.
- **Weather.** Each game's weather comes from the home stadium and the date (the real season week, or today for a quick game); domes and closed roofs play indoors, and international games use their city. Rain and snow make the ball slick (wilder throws, more drops and fumbles) and the footing slow; wind knocks down passes, deep ones most, and pushes punts, kickoffs and field goals with or against it (teams switch ends each quarter); cold shortens kicks. Coordinators run more and take fewer deep shots in bad weather, and kickers' range shrinks. It shows on the field (snow cover, falling rain or snow) and in the HUD, and can be forced from the menu (REAL / CLEAR / RAIN / SNOW / WIND). Bad weather also lowers scoring in simulated season games.
- **Blocking and coverage.** Linemen set a pocket and engage rushers; pass rushers win over time. Man and zone coverages play their assignments (zone defenders match routes in their area, deep defenders take the deepest threat), and play-action pulls the second level up.
- **Tackling.** Pursuit angles, broken tackles, gang tackles, yards after contact, fumbles (~1%, more on sacks), sacks, safeties and out-of-bounds.
- **Rules and clock.** Four quarters (5, 8, 10 or 15 minutes; 15 is the default and NFL length), halftime, two-minute warning, 2025 overtime (both teams get the ball), three timeouts per half, and a 40-second play clock with delay-of-game. The game clock keeps NFL pace: about 33 seconds run off between in-bounds plays (16 in a hurry-up, more when a leading team milks the clock), and it stops for incompletions, scores and changes of possession. Shorter quarters therefore mean proportionally lower scores.
- **Kicking.** 2025 dynamic kickoff (touchbacks to the 35), punts with fair catches, coverage and returns, distance-based field goals and 33-yard extra points.
- **Season mode.** Pick any team and play a full NFL season: the real 2026 NFL schedule (17 games over 18 weeks with a bye week, including the international games in Melbourne, Rio, London, Paris, Madrid, Munich and Mexico City), AFC/NFC division standings, 7-team playoffs per conference, and the Super Bowl. Play or sim each game; other games are simulated from team strength. The season hub also shows league leaders (passing, rushing, receiving, touchdowns, sacks, interceptions, tackles) and your team's player stats. Road games are in the other team's stadium, playoff games go to extra overtimes until there's a winner, and the season saves in your browser so you can resume it. When the regular season ends the league hands out awards (MVP, Offensive and Defensive Player of the Year, Coach of the Year, and a first-team All-Pro squad). After the Super Bowl you can keep the franchise going: start the next season and players develop or decline (a big year helps), every team drafts a rookie in a first round ordered by record (each team takes its weakest spot, and a rookie better than the starter takes the job), team ratings are recalculated from the new rosters and last year's record, home and away swap, and the hub keeps a franchise history. Franchise rosters apply only in Season mode; quick games always use the real 2026 rosters.
- **Quick games** against the CPU, in 2P coach mode, or online with a friend.
- **Player ratings** (45-99) for all ~1,800 players: elite QBs throw tighter and read better, good hands win contested catches, linemen win or lose their matchups, great backs break tackles, sure tacklers bring them down, and kickers/punters differ in range. Ratings show on the team-select cards.
- **In-game injuries**: a couple per game on average, more often to ball carriers, tacklers and tired players. An injury timeout stops the clock, the backup comes in off the depth chart, and the player is either questionable to return or out (concussions always out). Injuries are listed in the box score. In Season mode they carry over: players miss weeks (some knees end the season), simulated games produce injuries too, injured starters sit out your games and weaken their team in simulations, and the season hub shows an injury report for your team and your next opponent.
- **CPU vs CPU**: pick a home and an away team and watch the computer play both sides (play calls, timeouts, challenges and all), at 1x, 2x or 4x speed ([X]).
- **All 32 teams** with current 2026 starters (taken from team depth charts after the Nov 10, 2026 trade deadline, with everyone healthy — starters on injured reserve are back in the lineup), nickel defense with each team's strong safety (the SAM linebacker subs in on run calls), and full depth charts built from the active roster (healthy reserve-list players included, no practice squad): backups rotate in as starters tire (running backs and defensive linemen rotate, the slot receiver takes breathers), everyone gets fresh legs at halftime, and the bench comes in when a game is decided, team colors and home/away uniforms, and each team's own logo on the scorebug, menus, standings and midfield. The logos are loaded from ESPN's image CDN when the game starts (they are not stored in this repo and belong to the NFL and its teams); offline, or with LOGOS set to MASCOT, original mascot badges are used instead. In 1P the CPU defense gets quicker and tighter in coverage with the CPU skill setting (Rookie / Pro / All-Pro).
- **Decisions.** You choose on 4th down (go for it / punt / field goal) and after touchdowns (kick / go for 2); the CPU uses a situational chart.
- **Broadcast look.** Scorebug with timeouts and play clock, a play-by-play ticker, a box score at the final whistle, a fully marked field, stands and goal posts, and uniformed players (home team in color, away in white).

Controls: arrows or drag to move. QB: A/S/D/W/E throws to WR1/TE/WR2/SLOT/RB, Space throws to the most open receiver. Ball carrier: Space jukes; with no input the runner runs on his own. Defense: tap a defender or press Q to take the one nearest the ball; with no input he plays his assignment. T calls a timeout before the snap.

## Playing online (v7 and v8)

1. Both players choose **Online Room Code**.
2. One player clicks **Create Code** and sends the 4-letter code, or the link from **Copy Invite Link**, to a friend.
3. The other player enters the code and clicks **Join**, or just opens the link.
4. Each player picks their own team, then the player who created the room clicks **Kick Off**.

Whoever has the ball plays offense: pick a play, snap, run with drag/arrow keys, pass with A/S/D/W (or Space for the most open receiver), and hand off with E. The other player calls the coverage and controls one defender (yellow ring): tap any defender to take it over, or press Q to jump to the one nearest the ball. The offense can snap once the defense has called its coverage, or after 5 seconds.

v6 works the same way with Blue vs Red teams and a 5-character code.

Players connect directly to each other over WebRTC using [PeerJS](https://peerjs.com/). The public PeerJS server is used only for matchmaking, so there is no game server to run, and the page works on GitHub Pages as-is. The browser that created the room runs the game and streams it to the other player. Both players need an internet connection.

## Running locally

Open `index.html` in a browser, or open any individual HTML file directly to view a specific version. To try online play on one machine, serve the folder (for example `python3 -m http.server 8765`) and open the game in two browser windows.

## Publishing

The site is published in two places:

- **GitHub Pages** publishes the `main` branch root automatically.
- **Cloudflare** serves it at football.macworks.dev as an assets-only Worker named `football` (`cloudflare.config.ts`). Workers Builds deploys every push to `main` automatically: it runs `npm run build`, which copies the `*.html` pages into `dist/` and adds the Cloudflare Web Analytics snippet to each game page (see `scripts/build-site.mjs`), then `npx cf deploy dist`. Build logs are under the Worker's **Deployments** tab in the Cloudflare dashboard. To deploy by hand instead, run `npm install` once, sign in with `npx cf auth login`, then run `npm run deploy`. Visitor numbers are in the Cloudflare dashboard under Web Analytics.
- **Not published:** `SwiftStudentChallenge/` stays off both sites. The Cloudflare build only copies top-level `*.html` files, and `_config.yml` excludes the folder from GitHub Pages.
