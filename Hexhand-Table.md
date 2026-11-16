# Hexhand Table

The Hexhand Table is where two players sit down for a [[Duel]].

## Recipe

```
W W W
P   P
P   P
```
- **W** = Red Wool
- **P** = any Planks

## Sitting down to play

1. Hold your [[Card Catalogue]] and right-click the table.
2. Pick one of your decks. The table shows a waiting sign above it while you wait.
3. The match starts when a second player sits down.

During a match, press **Esc** to look around, and right-click the table to come back to the board. If you walk too far from the table, you lose your seat.

## Spectating

Right-click a table where a match is running (without sitting down) to watch it. You can see the board but not the players' hands. Press Esc or Leave to stop watching. Players can turn spectators off in their settings.

## Config

- `turnSeconds` (default 150): how long each turn lasts before the player passes automatically. 0 turns the timer off.
- `seatRange` (default 8): how far, in blocks, a player can walk from the table before losing their seat.

Both are in `hexhand-common.toml`.
