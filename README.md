# <img src="favicon.svg" alt="" height="28"> F404X Portfolio

The personal portfolio of **Enzo dos Santos (F404X)**, a Computer Science student who works with real estate registry operations and IT support in Brazil. The site brings together selected projects, my technical background, and ways to get in touch.

## Research

[F404X Research](https://research.f404x.net/): an independent platform for computational experiments, reproducible research, and open scientific knowledge. The platform is in alpha and the first studies have not been published yet.

## Selected projects

| Project | What it does |
| --- | --- |
| [Windhawk Inspector](https://github.com/luizbizzio/windhawk-inspector) | Reviews Windhawk mod source code in the browser and points to lines that contain potentially sensitive operations. |
| [Lune Bot](https://github.com/luizbizzio/lune-bot) | Automates WhatsApp group administration and provides utilities and mini-games through chat commands. |
| [A404DC](https://github.com/F404X/aidc-generator) | Generates QR codes and barcodes in the browser, with live previews, image exports, and batch generation. |
| [Cartigma](https://github.com/F404X/cartigma) ([play online](https://cartigma.f404x.net/)) | A multilingual geography deduction game with daily and free-play cases, interactive map guesses, adaptive evidence and investigation reports. |
| [AppTunnel](https://apptunnel.f404x.net/) ([source code](https://github.com/F404X/app-tunnel)) | A Windows app that routes selected programs through Proton VPN using WireGuard and WireSock. |
| [AniDeck](https://anideck.f404x.net/) | A web app for opening anime character card packs and building a collection across six rarities. Closed source; only the live app is linked. |
| [Learusskiy](https://learusskiy.f404x.net/) ([source code](https://github.com/F404X/learusskiy)) | An interactive Russian course with Cyrillic, step-by-step lessons, pronunciation practice, and a writing studio. |
| [Morse](https://morse.f404x.net/) ([source code](https://github.com/F404X/morse)) | A browser game for learning Morse code: tap for a dot, hold for a dash, and follow a map of the code tree that lights up as you key. |
| [Formula Wave](https://fwave.f404x.net/) ([source code](https://github.com/F404X/formula-wave)) | A low-poly 3D racing game for the browser, on desktop and mobile. Race the clock, chain drifts for points, or cruise an endless road and an open city. |
| [Just Fish](https://justfish.f404x.net/) | A pixel art fishing game for the browser. Explore themed areas, find fish that appear at different times of day, upgrade your gear, and complete the album. |
| [Arts](https://arts.f404x.net/) | A gallery of my drawings, from 2D illustrations to pixel art. Filter by category and enlarge any piece. |

The **About** and **Toolkit** sections cover my background in web development and automation, including JavaScript, React, Node.js, and WebSockets. In **Contact**, you can copy my email address or use the links below.

[LinkedIn](https://www.linkedin.com/in/santosenzo/) · [GitHub](https://github.com/F404X) · [Link hub](https://httpc.f404x.net/)

## Run the site locally

The portfolio is a static site built with HTML, CSS, and JavaScript. Open `index.html` in a browser or, with Python 3 installed, run the following from the repository root.

```sh
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). The site includes a light and dark theme and an interactive particle background that respects the browser’s reduced motion setting.

## Hosting

GitHub Pages publishes from `main`. The repository workflow updates the CSS and JavaScript version parameters when the assets change. To serve the same files on Cloudflare Pages, use the repository root as the output directory and leave the build command blank. Cloudflare Pages reads the response rules in `_headers`.
