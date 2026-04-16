## Does Crossroads work on modern Paper versions?

Yes. Crossroads has been packaged and loaded successfully on modern Paper environments, including current 1.21.x testing setups.

## Does Crossroads require Vault?

No. Crossroads prefers Coffers first and only uses Vault as a fallback.

## Can Crossroads work with other protection plugins?

Yes. Crossroads now supports a broader protection compatibility layer for AegisGuard, WorldGuard, GriefPrevention, Lands, Residence, Towny, and PlotSquared.

## Can I disable parts of the plugin?

Yes. Major systems can be turned off from `config.yml` under `features:`.

## Are homes, warps, kits, and moderation data persistent?

Yes. Crossroads persists player and server data across restarts using YAML, SQLite, or MySQL.

## Does Crossroads still work with AegisGuard?

Yes. Crossroads still supports AegisGuard `1.2.7`, and AegisGuard also keeps its extra ClaimBlocks and plot placeholder support on top of the broader protection layer.

## Can I use different worlds with different behavior?

Yes. Crossroads uses world profiles so homes, warps, spawns, and kits can be scoped by profile.

## Why does `/warp` or `/kit` open a menu?

If GUI support is enabled, those commands open menus by default instead of sending only text output.

## Why is RTP failing?

Possible reasons:

- the world is disabled for RTP
- no safe destination was found
- protection compatibility is avoiding claims, plots, regions, or town blocks
- an economy cost is enabled and the player cannot pay it

## Why is a Crossroads teleport being blocked?

Crossroads can now respect external protection plugins when teleports would place a player inside protected land they do not have access to.

Check:

- `protection.enabled`
- `protection.teleport-respect-entry`
- `protection.providers.*`
- whether the destination is inside a protected claim, plot, region, or town block
- whether the player has access in the relevant protection plugin

## Can I change message colors?

Yes. Crossroads uses a configurable semantic palette in `config.yml`.

## Does Crossroads include developer jars?

Yes. Crossroads ships with both `api` and `spi` jars for integrations and modules.
