# Phantom Doctrine -- Support Items

**status:** research-integrated
**last_reconciled:** 2026-12-25

Off-map support requires **Tactical Recon** on the mission location first (opens N/E/S/W support slots). Support costs **Command Points**, which regenerate slowly; Workshop upgrades add more points.

## Support power types (unlock progressively)

| Type | Unlock | Effect |
|---|---|---|
| **Spotter (Watcher)** | initial; buy extra via Vendor on the deploy screen | Reveals enemies in line-of-sight + reduces their dodge (marks them undodgeable for 1 turn) |
| **Sniper support** | Workshop craft from a blueprint found via trade contacts/Analytics | Silenced hits deal <100 damage; loud hits deal >100 damage |
| **Grenade launcher** (frag / gas / smoke) | later Workshop blueprint | Area-effect support strike |
| **Cleaner** | later Workshop blueprint | Reduces mission Heat |

**Two kinds of sniper.** The game's own text: *Sniper (silenced)* is "a silenced, rifle-caliber shot" that "does not trigger alarms"; *Sniper (loud)* is "a large caliber shot" that "triggers alarms" and always breaks infiltration.

**Is a sniper used up?** Bringing one on a mission does not use it up: the count was the same during and after the mission. In the mission saves the silenced sniper has no limit on uses and a 2-turn wait between shots; the Spotter waits 1 turn and the grenade launcher 2. Not known: whether firing takes one from your stock, and how many Command Points a shot costs, because no save shows a shot being fired.
_source: the game's English text (`TacticalGUI_SupportPowers`, `TutorialText`) and 12 saves from one campaign (`UseLimit`, `Cooldown`, item count), read 2026-12-25 · capture: local game files · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:datamine]`

**Related achievements:** *Tactical Support* = own one of each type in a playthrough; *Combined Arms* = use 4 support powers in one turn.

## Disguises (cross-reference)

Disguise assignment, slot limits, and the Actor perk are documented in `../mechanics.md` "Disguises & cover/awareness" -- not duplicated here.

## Armor vests

Confirmed present (implied by disguised-agent no-armor restriction in `mechanics.md`); item-level detail (specific vest types/stats) not researched.

_source: deep-research P1 2026-08-18 · capture: web_fetch · confidence: high (medium on the exact Sniper-support damage thresholds) · enemy-tier: 0-1 (see per-row tags: Spotter/Cleaner/Command-Points-general = none/tier 0; Sniper support and Grenade launcher blueprints = progression/tier 1, since they're gated behind Workshop unlocks not available at campaign start) · puzzle-tier: 0 · category: mainline · spoiler: none (progression for the two Workshop-gated types)_ [Confirmed: 2-3 sources per row]

## Sources

- gamepressure.com official guide.
- Phantom Doctrine Fandom Wiki -- Technology Tree.
