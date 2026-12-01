# UniversalBlock

A blocking plugin where each player chooses exactly what they want to hide about another player,
without changing anything for anyone else.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/block` | Opens the player list | `universalblock.use` |
| `/block <player>` | Opens that player's settings | `universalblock.use` |
| `/unblock <player>` | Clears everything you blocked on them | `universalblock.use` |
| `/block reload` | Reloads the config | `universalblock.admin` |

## What can be blocked

Visibility, public chat, private messages, join/quit/death messages, TPA, trades, party invites,
voice, TAB, sounds, particles, poses, graves, containers and claims. Social things (chat, DMs,
voice, TPA) are blocked both ways as soon as either player turns them on.

Settings are saved in SQLite and apply right away.

## Integrations

All optional: ProtocolLib (dev build for 26.x), Simple Voice Chat, TAB, EssentialsX, GSit,
InteractionVisualizer, AxGraves, CoreProtect and GriefPrevention. Other plugins can use the API in
`com.universalblock.api.BlockAPI`.
