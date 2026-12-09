# FeatherDiscos

Players make their own music discs in game. You send a link (YouTube, YouTube Music, SoundCloud,
Spotify) or an audio file, the server converts it and the disc plays in a regular jukebox for
everyone, since the sound goes into the server resource pack.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/disco <link> [name]` | Makes a disc from a link | `featherdiscos.criar` |
| `/disco enviar` | Gives you a personal upload page (file or link, plus the disc color) | `featherdiscos.criar` |
| `/disco meus` | Lists your discs | `featherdiscos.criar` |
| `/disco pegar <nº>` | Gives you another copy of one of your discs | `featherdiscos.criar` |
| `/disco receber` | Hands out discs that didn't fit in your inventory | `featherdiscos.criar` |
| `/disco cota` | How many you have left this week | `featherdiscos.criar` |
| `/disco pacote` | Re-sends the resource pack (Java) | `featherdiscos.criar` |
| `/disco lista` | Lists every disc on the server | `featherdiscos.admin` |
| `/disco apagar [nº]` | Deletes a disc (or the one in your hand) and rebuilds the pack | `featherdiscos.admin` |
| `/disco reconstruir`, `/disco status` | Rebuilds the resource pack or prints queue/pack status | `featherdiscos.admin` |

Everyone gets 5 a week, resetting Monday at midnight. Failed downloads don't count.
`featherdiscos.ilimitado` (also included in `featherdiscos.admin`) skips the limit.

## Setup

- Needs Jukebox Extended Reborn 2.2.7 and packetevents. Geyser is optional, for Bedrock players.
- Needs `python3` (`/usr/bin/python3`), `yt-dlp`, `deno`, `ffmpeg` and `ffprobe` on the server; tool paths go in `config.yml`.
- The plugin serves the pack and the upload page on `127.0.0.1:9880`. Put a reverse proxy in front of it and set `url-publica` to the public address.

Spotify doesn't give out the audio, so Spotify links are looked up on YouTube by artist, title and
duration.
