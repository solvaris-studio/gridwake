<h1 align="center">Gridwake</h1>

<p align="center"><b>Neon city, 2087. The grid went dark. Bring it back.</b></p>

<p align="center">
  <a href="https://gridwake.pages.dev"><img src="https://img.shields.io/badge/Play_now-in_your_browser-FF2E88?style=for-the-badge" alt="Play now in your browser"></a>
  <a href="https://www.youtube.com/watch?v=nO9wCvaoRjg"><img src="https://img.shields.io/badge/Watch-the_trailer-7A2BFF?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the trailer"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-Three.js-00D5FF" alt="TypeScript and Three.js">
  <img src="https://img.shields.io/badge/languages-English%20%7C%20Hebrew-FFB347" alt="English and Hebrew">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license"></a>
</p>

<p align="center"><b>English</b> · <a href="README.he.md">עברית</a></p>

<p align="center">
  <a href="https://gridwake.pages.dev"><img src="docs/images/demo.webp" width="800" alt="Driving through the neon city in pursuit of a courier van"></a>
</p>

Gridwake is a story-driven 3D game that runs in the browser: nothing to install, no account. You play Noga, a technician and courier, and work with ARIA, the city's mind, to light the city back up one district at a time.

## Four ways to play

<table>
  <tr>
    <td width="50%"><img src="docs/images/drive.webp" alt="Driving mission"><br><b>Driving.</b> A courier van with boost and drift.</td>
    <td width="50%"><img src="docs/images/on-foot.webp" alt="On-foot mission"><br><b>On foot.</b> A disconnector and surge charges against corrupted machines. Machines power down; nobody is hurt.</td>
  </tr>
  <tr>
    <td><img src="docs/images/breach.webp" alt="Breach puzzle"><br><b>Breaches.</b> Junction, cipher, recall and data worm puzzles under an alarm.</td>
    <td><img src="docs/images/defense.webp" alt="Grid defense mission"><br><b>Grid defense.</b> Power turrets through pylons and hold the substation against waves.</td>
  </tr>
</table>

- **Three districts, twelve missions** on a hub map, and six conversations with trust choices that lead to one of three endings.
- **Side work:** a courier board, field calls, grid shifts, terminal breaches and a training yard.
- **A garage** with three vans and upgrades, a codex, how-to-play cards, achievements and records.
- **Play your way:** keyboard, mouse, gamepad or touch; assist mode, text size and high contrast; English and Hebrew, right to left.

> **Status:** the whole campaign is in the game, and automated bot tests play the missions to a win. Manual play-testing is still in progress. Touch controls are new and have not been checked on a physical phone yet.

## Controls

| Where | Keyboard and mouse | Gamepad |
|---|---|---|
| Driving | W / S drive and brake, A / D steer, Space boost, Shift drift | Triggers drive and brake, stick steer, A boost, X drift |
| On foot | WASD move, mouse aim, Space or click fire, Shift dash, R reload, E swap, Q charge | Left stick move, right stick aim, A or RT fire, X dash, B reload, RB swap, Y or LT charge |
| Grid defense | Arrows or mouse choose a cell, Space or click place or remove a pylon, Shift start now | D-pad or stick, A, X |
| Grid shifts | Space or click place, Shift or right-click remove, R repair, E change structure | A, X, B, RB |
| Breaches | Arrows choose, Space open, turn or commit, Shift turn back, click and right-click | Stick or D-pad, A, X |
| Pause | Esc or P | Start |
| Menus | Enter select, Esc back | A select, B back |

Keys are read by their physical position, so they also work with a Hebrew keyboard layout. On a touch screen, the left thumb moves or steers, the right side aims and acts, grid defense is tap-to-build, and the puzzles are played by tapping.

## Run it yourself

You need [Node.js](https://nodejs.org/) 24 or newer and [pnpm](https://pnpm.io/) 11.

```sh
pnpm install
pnpm dev        # http://127.0.0.1:5191, on this computer only
```

`pnpm build` and then `pnpm preview` make and serve a production build.

<details>
<summary><b>How it is built, and the checks</b></summary>

TypeScript, [Three.js](https://threejs.org/), Vite and Vitest. Game rules and simulations run at a fixed 60 Hz and are separate from the 3D views, so they can be tested without a browser. Three.js is the only runtime library.

```sh
pnpm typecheck
pnpm test         # also checks that the game rules never touch Three.js, the DOM, the clock or random numbers
pnpm build
pnpm clean-room   # every non-code asset must be listed in PROVENANCE.json
pnpm licenses
```

The code, graphics and sound are original or generated in code. Every push to the default branch is built and published by `.github/workflows/cloudflare-pages.yml`; in a fork without the publishing secrets it builds and skips the upload.

</details>

Gridwake is built with the help of AI and reviewed by the developer.

## Privacy and security

Your save stays in your browser and the game itself sends nothing: see [`PRIVACY.md`](PRIVACY.md) ([Hebrew](PRIVACY.he.md)). To report a vulnerability, see [`SECURITY.md`](SECURITY.md).

## License

[MIT](LICENSE). Three.js has its own MIT license; the build writes its text to `dist/licenses.txt`.

<!-- solvaris-links:start -->

---

<p align="center">
  <b>Made by Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/projects/gridwake/">Project page</a> · <a href="https://solvaris-website.pages.dev/">More apps, games and extensions</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center">
  This project is free. If it helps you, you can support its development:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
