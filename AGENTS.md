# Agent instructions

## Goal
Build a reusable, court-centered NBA analysis video generator. Each daily episode covers three games in approximately four minutes, narrated in Burmese with English team names and statistics.

## Start here
Read DESIGN.md, ANIMATION.md, ARCHITECTURE.md, TASKS.md and README.md. Create a 15-second visual prototype first. Do not build the full episode until the user approves its look and motion.

## Implementation
- Use Remotion and React/TypeScript if practical. Choose the simplest reliable animation approach; use Three.js only if necessary for the court perspective.
- Set up dependencies, source folders, asset directories, rendering scripts and documentation automatically.
- Use deterministic frame-based animation. All scenes must be previewable and renderable offline once assets are available.
- Keep daily game information in structured JSON; never hard-code match data into reusable animation components.
- Use a polished basketball court as the main environment. Show injury pop-ups, court tactics, and animated statistics; avoid a static slideshow.
- Use only licensed, user-supplied, or original assets for published videos. Clearly label demo data and illustrative tactical movements.
- Never fabricate live injury reports, statistics, spreads or sources. Distinguish confirmed from questionable player availability and record data timestamps.
- Do not present match forecasts as guaranteed outcomes.
- Keep these documents current. Run available checks and render a preview before reporting success. Report any missing assets or failed checks truthfully.
