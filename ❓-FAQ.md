## Does Crossroads work on modern Paper versions?

Yes. Crossroads has been packaged and loaded successfully on modern Paper environments, including current 1.21.x testing setups.

## Does Crossroads require Vault?

No. Crossroads prefers Coffers first and only uses Vault as a fallback.

## Can I disable parts of the plugin?

Yes. Major systems can be turned off from `config.yml` under `features:`.

## Are homes, warps, kits, and moderation data persistent?

Yes. Crossroads persists player and server data across restarts using YAML, SQLite, or MySQL.

## Can Crossroads work with AegisGuard?

Yes. Crossroads supports AegisGuard `1.2.7` for protected-plot-aware teleports, RTP avoidance, placeholders, and optional ClaimBlocks-backed costs.

## Can I use different worlds with different behavior?

Yes. Crossroads uses world profiles so homes, warps, spawns, and kits can be scoped by profile.

## Why does `/warp` or `/kit` open a menu?

If GUI support is enabled, those commands open menus by default instead of sending only text output.

## Why is RTP failing?

Possible reasons:

- the world is disabled for RTP
- no safe destination was found
- AegisGuard compatibility is avoiding protected plots
- an economy cost is enabled and the player cannot pay it

## Can I change message colors?

Yes. Crossroads uses a configurable semantic palette in `config.yml`.

## Does Crossroads include developer jars?

Yes. Crossroads ships with both `api` and `spi` jars for integrations and modules.
