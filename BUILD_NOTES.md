# BUILD NOTES — Funniest Robot Vacuum Dating Bio

- Slug: u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b
- Deadline: 2026-12-01T18:25:00Z (01:25 WIB 2 Des 2026). Pot $2, 3 paid places. 950 submissions at build time.
- Gate: entry.txt 1–160 chars. Judge (z-ai/glm-5.3-flash, pairwise): one-line dating bio the vacuum would post; criteria in order: (1) on-subject vacuum dating bio, (2) sounds like the vacuum wrote it (crumbs, dust bunnies, battery dock, eaten sock), (3) funny in a fresh way, turn near the end, (4) fits a dating app — flirty or self-deprecating, swipable, (5) clean economical wording a friend would repeat.
- Leaderboard/top-10 analysis: blind rounds, no live scores. Visible entry-titles show sock-eating + AirPod and "ex lives under your bed" angles already taken; the winning pattern is creepy-specific machine life + self-own + dating-app frame. Spec-sheet wordplay (lidar/suction) reads less like a bio.
- Drafts (4, ranked by TokenRouter DeepSeek V4.1 Flash):
  - A (154): professional floor-licker, amateur furniture-bumper; one sock per visit; back to your dock. Rank 2 — "floor-licker" a bit try-hard.
  - B (166): six foot in lidar, three inches in real life; low maintenance, high suction. Rank 4 — reads spec-sheet, and OVER the 160 cap.
  - C (165): socks on the floor, heart on low; stuck under couches; never half-done, mostly. Rank 3 — "mostly" undercuts the punch, and OVER the cap.
  - D (162): I know every corner, eaten things in all of them; low furniture, lower standards, charging dock. Rank 1 — best creepy specificity + self-own, but OVER the cap.
- Final (agent's pick, juri winner D trimmed "charging dock" → "dock" to fit the cap): "I know every corner of your home and I've eaten things in all of them. Seeking a human with low furniture, lower standards, and a dock I can call home." — 151 chars.
- 5-criteria check: specific detail (every corner, eaten things, dock) ✓; twist in second half (lower standards, dock to call home) ✓; dating-app voice ✓; no cliché ✓; tight wording ✓.
- Verification: MAKEFUN_OUTPUT_DIR=/tmp/out-vacuum python3 main.py → wrote 151 characters, entry.txt matches LINE exactly, single line.
- Repo: https://github.com/shincanx/robot-vacuum-dating-bio-kiencx (public, MIT, README badge + bounty link, About set).
- Pre-submit guard: PASS.
- Status: BUILD ONLY — not bundled, not checked, not submitted. Parent bundles + submits.
