# White Elephant Trivia

A party game board built for a holiday white elephant gift exchange. Teams pick tiles, and the board mixes Bible trivia with physical challenges and music.

**Play:** [andrewylin.com/games/bible-trivia](https://andrewylin.com/games/bible-trivia)

## Categories

| Category | How it works |
|---|---|
| Books of the Bible | Guess the book from its scrambled letters. A hint describing the book is one click away. |
| Exodus in Emojis (Sets 1 to 3) | Name the Exodus story told in emoji. |
| Bible Stories in Emojis (Sets 4 to 10) | Name the Bible story, from anywhere in the Bible, told in emoji. A hint shows either the testament or the book it comes from. |
| Strength | One-on-one challenges between the player stealing a gift and the player defending it, such as wall sit and pushup duels. No time limits: whoever lasts longer or does more wins. A stopwatch is built in for holds. |
| Name That Song | The host plays a song of their choice and players name it. |

The Non-DC sets (Sets 11 to 20) use five categories with medium and hard questions:

| Category | How it works |
|---|---|
| Pop Culture | Movies, TV, music, games and sports trivia. |
| Name That Song | Name the song from a clue. A hint shows the artist. |
| Tough Exodus Trivia | Hard questions from the book of Exodus. A hint shows the chapter. |
| Fast Math | Mental math with a 15-second countdown. |
| Physical Challenges | One-on-one balance, strength and race challenges between the stealer and the defender, with a stopwatch for holds. |

Each category has five blank tiles that get harder from top to bottom. There are no point values, so the host decides how to score.

## Features

- Twenty sets with different questions, picked from the menu in the top right and grouped as Exodus focus (Sets 1 to 3), General Bible (Sets 4 to 10) and Non-DC (Sets 11 to 20)
- Letters are reshuffled for each Books of the Bible tile
- Stopwatch for Strength and Physical Challenges holds, and a countdown for Fast Math
- Put a tile back, or use it up when it has been played
- Used tiles are saved in the browser, so a refresh keeps the board
- Reset button brings back every tile in the current set

The host keeps score; there is no built-in scoreboard.

## Edit the questions

All content lives in the `VERSIONS` constant (each set has a `name` and a `group` for the menu) near the top of the `<script>` block, marked `EDIT YOUR QUESTIONS HERE`.

- Books of the Bible: `{ answer, blurb }`, where `blurb` is the hint
- Exodus in Emojis and Bible Stories in Emojis: `{ emoji, answer, detail, hint }`, where `detail` (shown under the answer) and `hint` are optional
- Strength and Physical Challenges: `{ title, desc, timer }`, where `timer` is seconds to count down, `'up'` for a stopwatch, or `null` for no timer
- Name That Song (Sets 1 to 10): shares `SONG_ITEMS`, five empty tiles
- Non-DC sets: built with `nonDC(setNumber, pop, songs, exodus, math, physical)`. The first four lists use `{ q, answer, hint }`, where `hint` is optional
