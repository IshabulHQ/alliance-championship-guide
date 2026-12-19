# Winter Siege — Deployments page

Single self-contained page: `index.html` (inline CSS/JS, no dependencies).
Framework only — castle assignments are TBD until R4/R5 set them each cycle.

## Update assignments each cycle

1. Open `index.html`, find the `MEMBERS` array at the top of the `<script>`
   (marked "EDIT ME EACH CYCLE"). That array is the only thing to edit.
2. For each member set:
   - `castle`: assigned castle/stronghold, e.g. `"Castle 1"`, `"Stronghold A"`.
     Leave `"TBD — set by R4/R5"` for anyone unassigned.
   - `squad`: `"1"`, `"2"`, or `"1+2"`. Leave `"TBD"` until assigned.
3. Add new members as new objects; delete leavers. Keep `ratio` in sync with
   the Alliance Championship guide (https://ishabulhaque.com/alliance-championship-guide/)
   — ratios were extracted from its Recommended ratio column on 2026-12-19
   (55 members). Default for unlisted members: 50/20/30.
4. Update the "Next cycle" line in the comment block.
5. Publish wherever the AC guide is hosted, then point the Wednesday Discord
   announcement at the page URL.

## Event rhythm (every 4 weeks, UTC)

Preview Mon–Tue · Matchmaking Tue 23:00 · Prep Wed–Thu (deploy 2 garrisons) ·
Scout Fri · Battle Sat · Results Sun. Next cycle: Jan 4–9, 2027.
