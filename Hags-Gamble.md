# Hag's Gamble

A coven of hags plays Hexhand too, and they don't play fair. Each one has rigged a board with witchery and conjured up what she thinks is an unbeatable play. You're the folk hero who sits down across from her and says: **nuh-uh.**

Every puzzle is a real match that starts in the middle of a round. The boards, hands and weather are laid out for you, and nothing is random. There's always a way to win. You just have to find the right order.

## How to play

1. Open the [[Card Catalogue]], go to **Home** and press **Hag's Gamble**.
2. Pick a puzzle. Locked puzzles open once you've beaten the one before.
3. Read the hag's challenge and the goal, then press **Deal me in**.
4. Play your cards. The goal is shown between the banners.

Stuck? Press **Hint** for a nudge, or **Retry** to deal the puzzle again. When you win, press **Next** for the next puzzle.

## Puzzles

| # | Puzzle | Hag | Difficulty |
|---|---|---|---|
| 1 | Strongest First | Granny Nettle | Tricky |
| 2 | Second Wind | Mother Mildew | Wicked |
| 3 | Thaw | Old Bramble | Witch-hard |

*(No spoilers here! Solutions could go on a separate page.)*

## Making your own puzzles

Puzzles are data files, so a datapack can add more. Each puzzle is a `.json` file in `data/<namespace>/hags_gamble/`. It sets:
- both boards, hands, graves and decks
- the weather
- the goal: win, win by a number of points, or win using at most a number of cards
- the hag's moves

See the comments at the top of `HagGamble.java` and the three built-in puzzles for the layout.
