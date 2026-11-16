# Config and Settings

## Player settings

Open the catalogue's **Settings** ribbon. Each setting shows a preview on the right page.

**Sound**
- **Card sounds:** the sounds cards and abilities make.
- **Board music:** match music and the victory/defeat fanfare.
- **Lute sounds:** hear lutes being played.

**Social**
- **Stickers:** show and hear the stickers players pop up.
- **Allow spectators:** let other players watch your matches.

**Interface**
- **Animated portraits:** hero and leader portraits bob, blink and glow.
- **Tooltip frames:** fancy faction frames on card tooltips (off = a plain box).
- **Always show details:** tooltips always show everything, as if Shift were held.
- **Your turn outline:** a thick outline around your side of the board on your turn (colour-blind friendly).

These are saved in `config/hexhand-client.toml`.

## Server config

`config/hexhand-common.toml`
- `turnSeconds` (default 150, 0 = no timer): seconds per turn before the player passes.
- `seatRange` (default 8): how far a seated player can walk from a table.

`serverconfig/hexhand-server.toml` (per world)
- `hexHandyCurrency` (default `"minecraft:emerald"`): the item the Hex-Handy takes as payment.
