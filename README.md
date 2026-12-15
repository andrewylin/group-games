# Group Games

Simple games to play in a group, built as single HTML files. No install, no build step, no backend.

| Game | What it is | Play |
|---|---|---|
| [Classroom Jeopardy](classroom-jeopardy/) | Jeopardy-style quiz board with player scoring and ten question sets | [andrewylin.com/games/classroom-jeopardy](https://andrewylin.com/games/classroom-jeopardy) |
| [White Elephant Trivia](bible-trivia/) | Holiday party board with twenty sets of Bible trivia, pop culture, fast math, physical challenges, and name-that-song | [andrewylin.com/games/bible-trivia](https://andrewylin.com/games/bible-trivia) |

## Run locally

Open a game's `index.html` in any modern browser, or serve the folder:

```bash
npx serve .
```

Each game saves its progress in the browser's `localStorage`, so a refresh does not lose the board.
