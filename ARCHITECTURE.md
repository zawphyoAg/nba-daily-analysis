# Proposed architecture

Remotion + React + TypeScript is the default recommendation; it is a video-rendering project, not a web application. Prefer SVG/CSS or planar court perspective initially. Add Three.js only if the prototype genuinely benefits from 3D.

```text
src/
  components/       court, player popup, labels, charts, team identity
  scenes/           matchup, injury, lineup, offense, defense, form, spread, summary
  animations/       reusable timing, paths, transitions
  compositions/     15s demo; later full episode
  data/             typed schemas, sample episode and loaders
public/
  players/
  team-logos/
  b-roll/
  audio/
  fonts/
references/         approved visual references
out/                rendered previews (ignored by Git)
```

## Data contract
Each episode has a date/timezone, games array, narration/asset references, and source metadata. Each match has home/away team, scheduled tip-off, availability entries with status and update time, projected lineup if available, offensive/defensive ratings and their season/sample period, net rating, recent games, optional ATS/home-away/rest metrics, opening/current spread with sportsbook/source and timestamps, and a short analytical summary including uncertainties.

Use null for missing facts. Validate that ratings share comparable time periods, net rating equals offensive minus defensive rating within rounding, and spreads use a consistent sign convention. Do not silently substitute fabricated numbers. Sample data must be separate from current data.

## Rendering
Use deterministic frame-based animations and composition props. Resolve assets locally through the rendering framework. Add npm scripts for local preview, validation, and MP4 render. Keep generated video, dependencies, caches, secrets and downloaded media out of Git. Document how to render and replace daily JSON. Preserve provenance and licenses for media.
