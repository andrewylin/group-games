# Classroom Jeopardy

A Jeopardy-style quiz board for a classroom or any group. Put it on a projector, add players or teams, and run the game from one screen.

**Play:** [andrewylin.com/games/classroom-jeopardy](https://andrewylin.com/games/classroom-jeopardy)

## Features

- Four categories (Pop Culture, Common Idioms, Fast Math, American History) with clues worth 100 to 500 points
- Ten question sets, picked from the menu in the top right
- Add players or teams, then mark each answer correct (+points) or wrong (minus points); manual +/- 100 adjustments on each score
- 15-second countdown timer on Fast Math clues
- Put a tile back, or use it up when it has been played
- Board and scores are saved in the browser, so a refresh keeps the game going
- Separate buttons to reset the current set's tiles, reset all scores, or remove all players and teams

## How to play

1. Open `index.html` in a browser (or use the link above).
2. Add each player or team by name.
3. A player picks a category and point value. Click the tile to show the clue.
4. Reveal the answer, then click Correct or Wrong next to whoever answered.
5. Highest score when the board is empty wins.

## Edit the questions

All content lives in the `CAT_INFO` and `VERSIONS` constants near the top of the `<script>` block, marked `EDIT YOUR QUESTIONS HERE`.

- `CAT_INFO` sets each category's name, icon, and an optional `timer` in seconds.
- Each set in `VERSIONS` has one list per category, with five `[clue, answer]` pairs ordered from 100 to 500 points.

Add a set by copying an existing one and giving it a new `name`.
