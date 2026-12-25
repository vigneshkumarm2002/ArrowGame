# Arrow Game

Click a colored circle to send the arrow on its row toward it. When the arrow hits, the circle turns gray. Use **Reset** to bring the colors and arrows back.

[Play in your browser](https://vigneshkumarm2002.github.io/ArrowGame/) · [Explore the animation](canvas.js)

## How it works

The game draws all four rows on one HTML canvas. A click is translated into canvas coordinates to find the selected circle. Each animation frame moves the corresponding arrow left, stopping it at the edge of the target.

To run locally, open `index.html` in a browser. Keep the JavaScript, stylesheet and audio file alongside it.
