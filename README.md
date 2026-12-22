# Candlepin Scores

A free scorekeeper for candlepin bowling, made for alleys without automatic scoring. It runs in a phone's browser, can be added to the home screen like an app, and works without a signal once it's set up.

**Open it:** https://kevinphughes.github.io/candlepin-scores/

## Features

- Tap the pins after each ball. Strikes, spares and the 10th box are scored for you.
- Up to 12 bowlers, with the current bowler's full sheet open and everyone else on one line.
- Undo, or tap any earlier box to re-enter it.
- Add late arrivals, mark people who leave early, and drag to change the order during a game.
- Optional Red and Blue teams, scored by total pins or by average per bowler.
- Share the final scores as text or as a picture of the scoresheet.
- A summary of the night: games, high game, average, strikes and spares for each bowler.

## Add it to an iPhone

1. Open the link above in Safari.
2. Tap **Share** (on newer iPhones it may be under **•••**), then **Add to Home Screen**, then **Add**.
3. Open the new icon while you still have a connection, and wait for **✓ Saved for offline use** at the bottom of the setup screen.

Always use the icon after that. Safari and the home screen app can keep separate scores.

## Using it

1. Enter names in throwing order, choose teams if you want them, and tap **Start game**.
2. After each ball, tap the number of pins it knocked down. For a foul or a miss, tap **0**.
3. When the game ends, share the results or start another one.

| To do this | Do this |
|---|---|
| Fix a mistake | Tap **Undo**, or tap the box to re-enter it |
| See another bowler's sheet | Tap their name |
| Change the order | Drag the **≡** grip |
| Add someone mid-game | Tap **+ Add bowler** |
| Mark someone as leaving, remove them, change their team or let them bowl now | Open their sheet and tap **⋯** |
| Clear old games from the summary | Tap **Start a new night** |

A **+** after a total means bonus balls are still to come. Nobody can be dragged above a bowler who is already on a later box or partway through one.

## Candlepin scoring

A game is 10 boxes, with up to three balls in each. Fallen pins stay on the lane between balls.

| Result | Score |
|---|---|
| Strike: all 10 on the first ball | 10, plus the next two balls |
| Spare: all 10 in two balls | 10, plus the next ball |
| All 10 in three balls | 10 |
| Anything else | The pins knocked down |

A strike or spare in the 10th box earns extra balls, for three in total. A perfect game is 300.

## Privacy

There are no accounts, ads or tracking code. Names and scores stay in the browser on your phone unless you share them. Deleting the icon or clearing website data can erase them.

## Development

It's plain HTML, CSS and JavaScript, with no dependencies and no build step.

| File | Purpose |
|---|---|
| `index.html` | The whole app: layout, styles, scoring and screens |
| `sw.js` | Service worker that saves the app for offline use |
| `manifest.webmanifest` | Name, colors and icons for the home screen |
| `icon-180.png`, `icon-512.png` | App icons |

To run it locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

GitHub Pages publishes every push to `main`. The app opens its saved copy first and downloads updates in the background, so a new version appears the second time you open it.

## License

[MIT](LICENSE)
