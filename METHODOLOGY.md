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

On 2026-12-18, JetBrains Junie CLI 26.12.2 (JetBrains AI individual
subscription) reviewed `index.html`, fixed repeated Start clicks creating
multiple animation loops, and created a minimal `.idea` web project
configuration. No IDE GUI was used; screenshots are still pending.

## Testing

Node.js was used to check the inline JavaScript syntax, confirm the
`window.__cloudDash` hook, and reproduce and check the repeated-Start fix
with a simulated DOM and animation-frame queue. No browser playthrough was
performed and no screenshot was captured in this session.
