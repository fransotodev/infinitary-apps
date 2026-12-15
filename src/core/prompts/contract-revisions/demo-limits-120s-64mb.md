# Demo limits in the crewmate's evidence paragraph

The captain chose, on the review of the raised demo limits, to tell crewmates the new limits: a card demo may run up to 120 seconds and 64 MB (it was 30 seconds and 16 MB).
The crewmate's evidence-folder paragraph (`src/core/pi/piResources.ts`) changes "max 30 s, 16 MB" to "max 120 s, 64 MB"; the 5 to 15 second working target, the frame rate, resolution and codec are unchanged.
Home: the crewmate's evidence-folder paragraph, which already named the demo limits; no rule is added and the fixed context grows by about zero tokens.

## Served sentence ledger

1. (prompt) Before: Use a demo when showing behavior over time helps: H.264 MP4 (yuv420p, -movflags +faststart), 5–15 s, ~1280 × 720 at 24 fps (max 30 s, 16 MB, 1920 × 1080 at 30 fps).
   After: Use a demo when showing behavior over time helps: H.264 MP4 (yuv420p, -movflags +faststart), 5–15 s, ~1280 × 720 at 24 fps (max 120 s, 64 MB, 1920 × 1080 at 30 fps).
   Mark: kept: same rule, numbers now the host's limits.
