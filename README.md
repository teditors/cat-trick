# Cat Trick

A cat logic puzzle that crosses the seating rules of cat sudoku games like Meowdoku with the card game Set.

**Play it: https://teditors.github.io/cat-trick/**

![A game of Cat Trick in progress](preview.jpg)

## Rules

Every square already has a cat in it. Choose which ones stay:

1. Pick exactly one cat in each row, each column and each walled room.
2. Picked cats never touch, not even at the corners.
3. Rooms come in threes of a color. For each color, check the three picked cats' coats, then their markings, then their eyes. Each time, the three must be all the same or all different.

Tap a cat once to put its light out, twice to pick it. Drag to put out a line of lights. Every board has exactly one answer and can be solved without guessing. The Hint button explains the easiest next step.

## Boards

| Level | Size | What to check |
| --- | --- | --- |
| Kitten | 6 by 6 | coats and markings |
| House | 6 by 6 | coats, markings and eyes |
| Alley | 9 by 9 | coats, markings and eyes |
| Tiger | 9 by 9 | the same, with harder reasoning |

Today is a House board on weekdays and an Alley board on weekends. Board numbers are the same for everyone, and a link such as `https://teditors.github.io/cat-trick/#tiger-12` opens that exact board.

## Files

- `index.html` is the whole game. There is nothing to build or install: open it in a browser.
- `preview.jpg` is the picture that shows when someone shares the link.

Cat Trick isn't connected with Set or Meowdoku.
