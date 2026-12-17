# Methodology

## Problem

Event booths need games a visitor can understand in seconds, finish in about
90 seconds, and replay immediately. Long tutorials or installs kill booth
throughput.

## Approach

- **One-screen loop**: catch falling orbs, dodge storm clouds. The goal is
  readable from the HUD alone (time, score, combo, lives).
- **Combo scoring** rewards streaks, so skilled players separate quickly
  without extra rules.
- **Rising difficulty**: spawn rate and fall speed increase as the 90-second
  timer falls, creating a natural climax before time runs out.
- **Dual input**: Arrow keys / WASD for booth keyboards, pointer drag for
  touch screens and tablets.
- **Zero-dependency single file**: plain HTML/CSS/JavaScript + Canvas 2D.
  It opens offline from a USB stick or local folder — no build, no server,
  no network risk at a venue.

## JetBrains tooling

To be completed by the entrant before submission: open this project in a
JetBrains IDE (e.g. WebStorm), make/verify edits there, and commit the
`.idea` folder as supporting evidence, per the official rules.

## Testing

Headless browser test: load the page, start a run programmatically, simulate
movement keys, and assert the game state advances (timer decreases, items
spawn, no console errors). A screenshot is captured for visual QA.
