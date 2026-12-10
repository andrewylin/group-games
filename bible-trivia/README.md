# White Elephant Trivia

A party game board built for a holiday white elephant gift exchange. Teams pick tiles to earn points, and the board mixes Bible trivia with physical challenges and music.

**Play:** [andrewylin.com/games/bible-trivia](https://andrewylin.com/games/bible-trivia)

## Categories

| Category | How it works |
|---|---|
| Books of the Bible | Guess the book from its scrambled letters. A hint describing the book is one click away. |
| Exodus in Emojis | Name the Exodus story told in emoji. |
| Strength | Physical challenges such as wall sits and pushup sprints, with a built-in countdown or stopwatch. |
| Name That Song | The host plays a song of their choice and players name it. |

Each category has five tiles worth 100 to 500 points.

## Features

- Three versions with different questions, picked from the menu in the top right
- Letters are reshuffled for each Books of the Bible tile
- Countdown and count-up timers for Strength challenges
- Put a tile back, or use it up when it has been played
- Used tiles are saved in the browser, so a refresh keeps the board
- Reset button brings back every tile in the current version

The host keeps score; there is no built-in scoreboard.

## Edit the questions

All content lives in the `VERSIONS` constant near the top of the `<script>` block, marked `EDIT YOUR QUESTIONS HERE`.

- Books of the Bible: `{ pts, answer, blurb }`, where `blurb` is the hint
- Exodus in Emojis: `{ pts, emoji, answer }`
- Strength: `{ pts, title, desc, timer }`, where `timer` is seconds to count down, `'up'` for a stopwatch, or `null` for no timer
- Name That Song: shares `SONG_ITEMS`, which only sets point values
