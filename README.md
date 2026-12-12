# vdkarthikeya.github.io

Source for my portfolio, live at [vdkarthikeya.github.io](https://vdkarthikeya.github.io). Plain HTML, CSS and vanilla JavaScript on GitHub Pages. No framework, no build step.

The hero is a real neural network learning in your browser: a small MLP trains live on two interleaved spirals and draws its own decision boundary behind my name.

<p align="center"><img src="docs/img/hero-dark.png" alt="The portfolio hero in dark mode: my name and intro on the left, a neural network's decision boundary drawn live on the right" width="900"></p>

<p align="center"><img src="docs/img/hero-light.png" alt="The same hero in light mode" width="900"></p>

Both shots are the hero after the network has finished training, so the boundary is a clean fit. On the live site it keeps learning while you watch. Click the field to add a point.

## How the page is built

```mermaid
flowchart TD
    D["data.js<br/>all content (siteData)"] --> A["app.js<br/>render functions"]
    A --> S1["About and Education"]
    A --> S2["Experience<br/>category toggle, expandable rows"]
    A --> S3["Projects<br/>one card grid"]
    A --> S4["Courses and Contact"]
    A --> T["Sticky tab bar<br/>scroll-spy"]
    A --> H["hero.js"]
    N["net.js<br/>hand-written MLP"] --> H
    H --> C["Canvas background<br/>field, contours, points"]
    S3 --> P["Project demos<br/>play only while in view"]
    P --> P1["Recordings (mp4)"]
    P --> P2["Scheme terminal, typed out"]
    P --> P3["SightLine schematic<br/>sightline.js"]
    I["index.html<br/>shell only"] --> A
    ST["styles.css<br/>sightline.css"] --> I
```

All content lives in `data.js`. `index.html` is only a shell, so every word on the page can be changed in one file.

## The hero

```mermaid
flowchart LR
    A["Two spirals<br/>110 points per class"] --> B["MLP 2-16-16-1<br/>tanh, tanh, sigmoid"]
    B --> C["Binary cross-entropy"]
    C --> D["Backprop and Adam<br/>full batch, one epoch per frame"]
    D --> B
    B --> E["Evaluate on a grid"]
    E --> F["Fill, contours, boundary<br/>marching squares"]
    G["Click adds a point"] --> A
    H["Data slowly rotates"] --> A
```

The network is written from scratch in `net.js` (forward pass, backward pass and Adam). It pauses offscreen and on hidden tabs. With reduced motion it trains offscreen and paints one finished frame.

## Files

| File | Job |
|---|---|
| `data.js` | all site content |
| `app.js` | rendering, tab scroll-spy, row toggles, project demo playback |
| `net.js` | the MLP and the spirals dataset |
| `hero.js` | the Live Training hero |
| `sightline.js`, `sightline.css` | looping schematic for the SightLine card |
| `styles.css` | styling, light and dark themes |
| `resumes/` | hosted resume PDFs and LaTeX sources |

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Related repos

- [resume-tailor](https://github.com/vdkarthikeya/resume-tailor): the tool that tailors the resumes hosted here.
