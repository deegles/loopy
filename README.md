# Loopy

[Play Loopy](https://deegles.github.io/loopy/) · [Read the original PDF](coloring-puzzle.pdf) · [Explore the game source](index.html)

Fill each region using the smallest possible palette. Two regions that touch, even at a single corner, must have different colors. Leave the outside white.

## Original puzzle and credit

[**u/elemenohpee**](https://www.reddit.com/user/elemenohpee/) shared the puzzle and their solving method in [the original r/mathematics thread](https://www.reddit.com/r/mathematics/comments/1yj3aim/did_you_ever_make_these_doodles_as_a_kid_turns/).

The [original ten-page PDF](https://deegles.github.io/loopy/coloring-puzzle.pdf) is included unchanged. Loopy is an interactive adaptation. Its 12 boards are hand-traced from the distinct diagrams, and Plan mode follows the document’s strategy of numbering regions to color later.

## Play and experiment

Open the game online or download `index.html` and open it in a browser. The game runs offline with no build step. The PDF is optional.

- Try [Double Take](https://deegles.github.io/loopy/#p6) alongside pages 4–5 to see how two different guesses play out.
- Use **Plan mode** to save regions for later. Fill the unnumbered spaces, then work backwards through the numbers.
- Draw your own closed loop and use **Share** to send a puzzle link.

## Explore the proof

Open **? → How it works** for an interactive diagram and a guided reading of the JavaScript and Dafny code. Download `Loop.dfy` from that view and run `dafny verify Loop.dfy` with Dafny 4.11.0.

Given the region IDs at each crossing, the verified engine builds the neighbor graph, checks moves and wins, searches for completions, and finds the minimum palette. The proof also covers the single-step deferral rule. Curve tracing, input conversion and the browser interface are outside the proof.
