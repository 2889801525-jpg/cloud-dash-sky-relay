# AI-Powered Workflow Story (Draft)

> Draft for the Bonus Prize (Best AI-Powered Workflow Story). Finalize with
> the actual JetBrains IDE / Junie / Air session details before submitting.

## What we built

Cloud Dash: Sky Relay — a 90-second, zero-dependency booth mini game
(single HTML file, Canvas 2D, keyboard + touch).

## How AI helped

- Brainstormed booth constraints (90 seconds, instant comprehension,
  replayability) and turned them into a one-screen catch-and-dodge loop.
- Drafted the game logic: combo scoring, 3-lives storm penalty, and a
  difficulty ramp tied to the countdown timer.
- Generated the headless test approach: a small `window.__cloudDash` hook
  lets automated checks start a run and read game state without touching
  gameplay code.

## What we verified by hand

- Played full runs with keyboard and touch drag.
- Checked HUD readability at booth distance and small-screen layout.
- Confirmed the game runs fully offline with no external requests.

## TODO before submission

- [ ] Record the JetBrains tool used (IDE name/version, Junie/Air usage).
- [ ] Add screenshots of the IDE session.
- [ ] Link the public repository and demo video.
