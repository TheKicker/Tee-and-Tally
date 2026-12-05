<h1 align="center">Tee &amp; Tally</h1>

<p align="center"><b>The Golf card game scorecard.</b> Lowest score wins.<br>
Add your players, enter each hole, and let Tee &amp; Tally do the math. Then crown the winners on a medal podium and share it with <b>#TeeAndTally</b>.</p>

<p align="center"><a href="https://tee-and-tally.netlify.app"><b>Play it at tee-and-tally.netlify.app</b></a></p>

![Tee & Tally scorecard on an iPad, holes across](docs/scorecard-ipad.png)

## Features

- **Any number of players.** Add or remove players at any time. Tap a name to rename it.
- **9 or 18 holes**, with automatic running totals thru holes 3, 6, 9, 12, 15 and 18.
- **Live standings.** The leader is marked in gold and red as you type.
- **Holes across** on tablets and laptops, like a printed golf scorecard. **Holes down** on phones.
- **Medal podium** when the game ends: gold, silver and bronze, full scores, and a one-tap **Share your victory** image sized for social media.
- **Saved on your device.** Close the tab and pick up where you left off.
- **Accessible.** Tested against WCAG 2.1 AA with full keyboard and screen reader support, in light and dark mode.
- **No build step, no backend.** One HTML file plus Vue 3 from a CDN.

<p align="center">
  <img src="docs/podium.png" alt="Podium screen with gold, silver and bronze medals and full scores" width="62%">
  <img src="docs/scorecard-phone.png" alt="Scorecard on a phone, holes down" width="22%">
</p>

## How to play Golf

We play 9-card Golf: three rows, three columns.

**What you need:** two decks of normal playing cards (keep the jokers in), at least 3 players, and of course the Tee &amp; Tally score tracker.

**Card values**

| Card | Points |
| --- | --- |
| Ace | 1 |
| 2 through 10 | Face value |
| Jack, queen, king | 10 |
| Joker | −2 |
| Three matching cards in a row (side to side) | 0. Columns don't count. |

**Playing a hole**

1. Each player gets nine cards face down in a 3 × 3 grid. Put the rest face down as the draw pile, and flip the top card over to start the discard pile.
2. To start, each player turns three of their cards face up.
3. On your turn, draw the top card from the draw pile or the discard pile.
4. Swap it for any card in your grid, face up or face down, and discard the card you replaced. Or discard the card you drew and turn one of your face-down cards over. Careful: don't discard something the next player needs!
5. When one player has all nine cards face up, everyone else gets one last turn. So play quick, and play smart!
6. Turn every card face up and add up your grid. Enter each player's total on the scorecard.

Play 9 or 18 holes. The lowest total wins.

**Try a variation.** We're pro variation:

- **Penalty stroke:** if the player who flips their last card doesn't have the lowest score for that hole, their score doubles.
- **Mulligan:** once per game, each player can put a drawn card back and draw again.
- **Clean sweep:** columns of three matching cards score zero too, not just rows.
- **Back nine:** in an 18-hole game, scores on the last hole count double.

## Share your victory

When the last hole is in, tap **Game over · see the podium**, then **Share your victory**. You get an image like this, and a caption is copied for you. Post it with **#TeeAndTally** so every game night lands in one place.

<p align="center"><img src="docs/share-image.png" alt="Example share image with podium and full scores" width="360"></p>

## Run it yourself

It's a static site, so you don't need to install anything.

- **Locally:** open `index.html` in a browser.
- **Netlify:** connect this repo. `netlify.toml` already sets the publish directory, and there's no build command. You can also drag the folder onto [Netlify Drop](https://app.netlify.com/drop).
- **Any static host** works: GitHub Pages, Cloudflare Pages, Vercel and others.

If you deploy to a different address, update the URLs in `index.html` (canonical and Open Graph tags), `robots.txt` and `sitemap.xml`.

## Project files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and Vue components |
| `og-image.png` | Link-preview image for social media and messages |
| `apple-touch-icon.png` | Home-screen icon |
| `robots.txt`, `sitemap.xml` | Search engine hints |
| `netlify.toml` | Netlify settings |
| `docs/` | Screenshots for this README |

## License and attribution

Tee &amp; Tally is licensed under the [Apache License 2.0](LICENSE). You're welcome to use, change and share it, personally or commercially, **as long as you keep the [NOTICE](NOTICE) file and credit "Tee &amp; Tally by TheKicker"** with a link back to this repo.

The Tee &amp; Tally name, wordmark and #TeeAndTally hashtag aren't covered by the license, so please don't use them to brand your own fork.

<p align="center"><a href="https://buymeacoffee.com/cavlemasters">☕ Buy me a coffee</a> · Made for game night.</p>
