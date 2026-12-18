# AI-Powered Workflow Story

## JetBrains Junie session

On 2026-12-18, JetBrains Junie CLI 26.12.2 (JetBrains AI individual
subscription) reviewed `index.html`, fixed repeated Start clicks creating
multiple animation loops, and created a minimal `.idea` web project
configuration. No IDE GUI was used; screenshots are still pending.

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
- Reviewed the game and reproduced the repeated-Start bug with a Node.js
  harness using the existing `window.__cloudDash` hook.
- Guarded the Start handler against repeated clicks during an active run.
- Created the `.idea` web project configuration and checked its XML.

## Verification in this session

- Checked inline JavaScript syntax with Node.js and confirmed the
  `window.__cloudDash` test hook remains present.
- Reproduced the repeated-Start bug and checked the fix with a Node.js
  harness. No browser playthrough was performed in this session.

## What we verified by hand

- Played full runs with keyboard and touch drag.
- Checked HUD readability at booth distance and small-screen layout.
- Confirmed the game runs fully offline with no external requests.

## Links

- Repository: https://github.com/2889801525-jpg/cloud-dash-sky-relay
- Demo video: https://youtu.be/S_3fMnpHVK4

## TODO before submission

- No Junie/IDE session screenshots were captured in the 2026-12-18
  Junie CLI session; the fix is evidenced by the commit diff and the
  `.idea` configuration in this repository.
