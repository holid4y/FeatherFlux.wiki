# Expendable Backpacks (FeatherFlux fork)

This is a fork of [Expendable Backpacks](https://github.com/Shweit/Expendable-Backpacks) by Shweit.
The original tiers and Enderpacks are still there, but on FeatherFlux crafting is off and everyone
gets one personal backpack instead.

## What I added

- A backpack locked to the last hotbar slot. It can't be dropped or lost, and it comes back after death.
- Its size follows the highest origin level the player ever reached (read from `fluxorigins:max_level`), from 9 to 54 slots. It never shrinks.
- An upgrade tree (`/mochila arvore`): Coletor, Reabastecer, Bolso de Pesca (EvenMoreFish), Saqueador (Lootin), Adega (BreweryX) and Toca-discos (FeatherDiscos). Upgrades whose plugin isn't installed show as unavailable.
- An optional backpack on the player's back (Java only, off by default), through packetevents.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/mochila` | Opens the backpack | `mochila.usar` |
| `/mochila arvore` | Opens the upgrade tree | `mochila.usar` |
| `/mochila tocar`, `/mochila parar` | Plays or stops a disc from the backpack | `mochila.usar` |
| `/mochila ver <player>` | Opens someone else's backpack | `mochila.admin` |
| `/mochila info <player>` | Shows a player's backpack size, progress and upgrades | `mochila.admin` |
| `/mochila recarregar` | Reloads the backpack config | `mochila.admin` |

Everything is in the `mochila` section of `config.yml`.
