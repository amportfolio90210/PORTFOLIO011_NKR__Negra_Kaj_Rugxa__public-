# PORTFOLIO011_NKR__Negra_Kaj_Rugxa__public-

[+]

{ Password is in ISKCON2025 -> Aug/Sep entries }

[+]
# Ping

A Pong-style table tennis game with one twist: **shrinking paddles**.

Every time you return the ball, your bat gets a little shorter. When someone scores, both bats snap back to full size. The ball also speeds up slightly with every return, so long rallies get tense quickly.

The whole game is a single self-contained file: `ping.html`.

## Running it

Open `ping.html` in any modern browser. No install or build step is needed. The only thing it loads from the internet is the Rubik font, and it falls back to a system font when offline.

## How to play

Choose **Play the computer** or **Two players**. First to **7** points wins.

| Action | Red bat (left) | Black bat (right, two-player mode) |
|---|---|---|
| Move up | `W` | `↑` |
| Move down | `S` | `↓` |
| Mouse / touch | Move or drag on the table | Drag on the right half of the table |

- In one-player mode, the arrow keys also move the red bat, and the mouse or touch controls it anywhere on the table.
- `Space` or the **Pause** button pauses and resumes. The game also pauses by itself if the window loses focus.
- Where on the bat the ball hits sets the return angle: hit it near an end for a steeper shot.

## The shrinking-paddle rule

- Each bat starts at **120 px** (on a 900 × 540 table).
- Each return takes **10 px** off the bat that hit the ball. The bat shrinks toward its centre and briefly flashes white.
- A bat never gets shorter than **36 px**.
- When a point is scored, **both** bats return to full size.
- The bars under the table show how much of each bat is left.

## Other details

- Ball speed starts at 380 px/s, rises 4.5% per return, and is capped at 900 px/s.
- The computer predicts where the ball will arrive, including wall bounces. Its aim gets less accurate as a rally goes on, and it moves slower than a human-controlled bat, so long rallies are winnable.
- Short beeps play on hits, and their pitch rises with the rally. Sound starts after you click a start button, as browsers require.
- A rally counter appears at the top of the table, and the end screen shows the longest rally.

## Tuning

The main constants are at the top of the script in `ping.html`:

| Constant | Default | Meaning |
|---|---|---|
| `FULL` | `120` | Full bat length (px) |
| `STEP` | `10` | Length lost per return (px) |
| `MIN` | `36` | Shortest a bat can get (px) |
| `WIN` | `7` | Points needed to win |
| `R` | `9` | Ball radius (px) |
| `PW` | `14` | Bat thickness (px) |

Ball speed and its increase per hit are set in `serve()` and in the hit code in `step()`.


[+]
