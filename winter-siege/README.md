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

## Attack assignments (Saturday battle)

Edit the `ATTACK_ASSIGNMENTS` array next to `MEMBERS` in `index.html`
(marked "EDIT ME EACH CYCLE"), after Friday scouting. One object per enemy
target: `target`, `order` (1 = hit first, weakest Primitive first),
`attackers` (member names — must match `MEMBERS` names so member search
shows their assignment), `attacks_each` (weaker players max 2 per target),
`notes`. The Attack Plan section renders target cards in priority order
with attacker chips and total attacks. Default rows are TBD framework only.

Battle rules on the page (Lisa, Nov 14): 20 attacks each, 3 now +1 every
2 hours, no carry-over; one stronghold/one target at a time; attack early,
return for regen attempts.

## Images

Originals in `img/` locally; published page embeds resized copies as data URIs (GitHub connector push is text-only, no hotlinks): Winter Siege battlefield map
(topuplive.com), stronghold/garrison (whiteoutsurvival-community.com),
capital siege artwork (whiteoutsurvival.wiki gallery), fortress town
(bahamut.com.tw). Downloaded 2026-12-19 after referer preflight.
