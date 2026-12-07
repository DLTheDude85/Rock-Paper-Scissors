# Rock Paper Scissors

> Beat the computer at the classic hand game and keep track of the score.

![Rock Paper Scissors screenshot](screenshot.webp)

**Play it live:** <https://devinleetech.com/games/rock-paper-scissors/index.html>  
Part of my [browser games collection](https://devinleetech.com/games.html) · Category: Quick classics · Build level: Beginner

## How to play

- Pick Rock, Paper or Scissors. The computer picks at random.
- Rock beats Scissors, Scissors beats Paper, Paper beats Rock. A tie gives nobody a point.
- **Reset game** clears the scores and history.

## Features

- Running score for you and the computer
- Round history showing the last 10 rounds (older rounds drop off so the page never grows forever)
- Clear win / lose / tie message after every round

## What I built and what it shows

- Used `data-` attributes on the buttons so one piece of JavaScript handles all three choices.
- Kept the rules in a simple lookup of what beats what instead of a long chain of `if` statements.
- Capped the history list so the page stays fast no matter how long you play.

## Tech

Plain HTML, CSS and JavaScript only: no images, libraries or build steps. It is a static site: no server, no build step and no external libraries, so it runs from any static host (I use GitHub and Cloudflare Pages).

## Files

```text
index.html  Page layout
styles.css  All styling
script.js   Rules, scoring and history
```

## Run it on your own computer

Open `index.html` in a browser. Nothing else is needed. (Optional: run `python3 -m http.server 8000` in this folder and open <http://localhost:8000/index.html>.)

## Customising

`INTRO_MESSAGE` and `MAX_HISTORY` at the top of `script.js`. Each file starts with comments explaining how it is organised.

## Saved data

None. Scores last until you reload or press Reset game. If the browser blocks storage (for example in private mode) the game still works, it just won't remember anything.

## Notes

- The **Back to Games** link in `index.html` points to `../../games.html`, the Games page of my website. If you run this folder on its own, change or remove that link.
- Works with mouse, touch and keyboard where the game allows it, on both phones and desktops.
