# VoidGather — gathering spots on your map

**Status:** v0.1.0 prototype (2026-10-06), dev-local, junctioned into BOTH `_retail_` and `_classic_beta_` (WoW Forever).
**CurseForge project 1730949** (created 2026-10-06, awaiting moderation; first file 9084698 = 0.1.0, tagged 12.1.x +
WoW Forever 1.60.1). No public GitHub mirror, no Discord channel yet. TOC `## Interface: 120100, 16001`.

## How it works
- **Detection (Gather.lua):** `UNIT_SPELLCAST_SENT` for the player gives the spell + target name ("Copper Vein").
  Gathering = spell whose LOCALIZED name matches a base profession spell (Mining 2575, Herb Gathering 2366,
  Skinning 8613) — so every expansion's own gather cast counts. On `UNIT_SPELLCAST_SUCCEEDED` with the same castGUID
  the node is recorded at the player's position. SENT `target` is ConditionalSecret → `issecretvalue` guard; if
  hidden, the spot is named after its first loot item on `LOOT_OPENED`.
- **DB:** `VoidGatherDB.nodes[mapID] = { {k,n,x,y,c,t} }`, merged within `KINDS[k].merge` yards (12 for nodes,
  45 for skinning — corpses cluster into "skinnable mobs here" areas).
- **Pins.lua/xml** MapCanvas provider (VoidSweep pattern; skip in combat), **Minimap.lua** manual placement
  (VoidSweep math), **Waypoint.lua** `C_Map.SetUserWaypoint` + auto-clear on arrival.
- **Tracking.lua** optional flip Find Minerals (2580) / Find Herbs (2383) via `C_Minimap.SetTracking`, only while
  moving/mounted, out of combat, not casting/looting. If the client allows both at once (retail) it just enables both.
- **MapButton.lua** world-map menu (filters, minimap pins, auto-track, sharing, session loot).
- **Sync.lua** crowd sharing over hidden custom channel `VoidGatherNet` (prefix `VGATHER`, proto 1; stock
  channels reject addon msgs — VoidSweep proof). `N:` live share of a NEW own spot (2s after the gather so loot
  names it), `Q:mapID` on zone change (15 min cooldown per map), `B:` batched answer of OWN spots only — answerers
  wait 1-6s random and stand down if another `B` for that map arrives first. Inbound is untrusted: strict
  patterns, `cleanName` strips `|;,:`+control and caps 40 bytes, coords 0..9999, `C_Map.GetMapInfo` map check,
  40 msgs/min/sender, 1.1s outbound pacing. Shared spots live in `VoidGatherDB.shared[mapID]` (cap 2000/map),
  drawn smaller + faded (0.5, 0.8 once 2+ players), removed when you gather there. `/vg net` = self-echo test,
  `/vg share` = toggle (default on). Never relays others' spots, so a forged spot can't spread.

- **Kinds:** mining, herb, skin, **lumber** (Midnight housing; cast "Woodchopping" 1239682, target "Thalassian
  Lumber" — SENT target is NOT secret for gathering in retail). `/vg debug` prints every player cast
  (spellID, name, target, matched kind) — use it to find the cast for any new gather type.

## Verified in game (2026-10-06)
- Forever: Copper Vein mined → saved + pin; `/vg net` echo OK on VoidGatherNet.
- Retail (Vede): Woodchopping → Lumber spot saved + pin.
- NOT yet: retail mining/herb/skin, two-player sharing, pin-click waypoint, `/vg stats`.

## Open / next
- CurseForge project must be created by the user on the website (API can't create projects); then add the ID
  to `tools/cmd/upload-curseforge/main.go`, add to the hub list, and release. README + CHANGELOG ready (0.1.0).
- Ideas: starter seed per zone (public spawn data), skill-level requirements per node, fishing pools, routes.
