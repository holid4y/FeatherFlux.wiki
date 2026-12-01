# FluxOrigins

Origins as a normal Paper plugin, using only the Paper API (no NMS, no client mod). When you join
for the first time you pick one of 21 origins, each with its own powers and weaknesses.

## How it works

- New players get the origin menu on join and can't walk until they pick one.
- Active skills are sneak + F (swap hands). Only some origins have one.
- Playing the way your origin likes gives origin XP, separate from vanilla XP. Levels go from 1 to 10 and each one adds a small permanent bonus.
- The highest level a player ever reached is saved on the player as `fluxorigins:max_level`, so other plugins can read it (the backpack uses it).

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/origin` | Opens the menu, or your progress if you already have an origin | `fluxorigins.select` |
| `/origin info` | Shows your origin | `fluxorigins.select` |
| `/origin set <player> <origin>` | Sets someone's origin | `fluxorigins.admin` |
| `/origin reset <player>` | Clears someone's origin | `fluxorigins.admin` |
| `/origin addxp`, `/origin setlevel` | Progression tweaks | `fluxorigins.admin` |
| `/origin reload` | Reloads the config | `fluxorigins.admin` |
| `/origin debug` | State, performance counters and integrations | `fluxorigins.admin` |

## Optional integrations

GriefPrevention (area powers skip protected targets) and AxGraves (origin wings never end up in a
grave). Each one can be turned off in `config.yml`. Every origin can also be turned off there.
