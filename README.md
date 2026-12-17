# Cloud Dash: Sky Relay

A 90-second event-booth mini game built for the Cloud9 × JetBrains Hackathon, Category 3 (Event Mini Game).

## How to play

Open `index.html` in any modern browser — no build step, no dependencies.

- Press **Start 90s Run**.
- Move with **Arrow keys / WASD**, or **drag** on touch screens. Your cloud stays inside the dashed control zone in the lower half of the screen.
- Catch blue energy orbs (+10 × combo), gold orbs (+50 × combo), and rare Christmas trees (+100 × combo).
- Dodge storm clouds and lightning bolts: each hit costs one of 3 lives and resets your combo.
- Difficulty rises as time passes — items fall faster and hazards appear more often, within a capped ramp so the run stays fair.
- The run ends at 90 seconds or when lives run out. Chase a high score!

## Why it fits a booth

- Instant to understand: one button, one goal, 90 seconds.
- Keyboard and touch both work, so it runs on a booth PC, laptop, or tablet.
- Difficulty ramps up as the timer falls, keeping short sessions exciting.

## Tech

Single-file HTML/CSS/JavaScript with Canvas 2D rendering. No external assets, fonts, or network calls, so it works offline at an event.

## License

MIT — see `LICENSE`.
