<p align="center"><img src="docs/images/cover.png" alt="Gem Block Pop | Developer site" width="100%" /></p>

# Gem Block Pop | Developer site

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-245B79?style=flat-square) ![HTML](https://img.shields.io/badge/HTML-594495?style=flat-square) ![app-ads.txt](https://img.shields.io/badge/app--ads.txt-106554?style=flat-square)

The developer page for Gem Block Pop links players to Android releases and the game privacy policy. This repository also stores the publisher’s authorized seller file.

[Open the site](https://techdev-haris.github.io/vampire883.github.io/) · [Game repository](https://github.com/techdev-haris/gem-block-pop) · [Privacy policy](https://techdev-haris.github.io/gem-block-pop/privacy-policy.html) · [Seller file](app-ads.txt)

## Maintain the page

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Player-facing links and page styles. |
| [app-ads.txt](app-ads.txt) | Plain-text seller declarations. Change entries only after confirming the publisher records. |
| [.nojekyll](.nojekyll) | Serve the repository as static files. |

## Preview a change

From the repository root, run `python -m http.server 8080 --bind 127.0.0.1`. Open [the local page](http://127.0.0.1:8080/) and check the links at narrow and wide screen sizes. No build step is required.

## Publishing checks

GitHub Pages serves this project from the root of `main` under the `/vampire883.github.io/` path. Confirm the deployed page and seller file after each change. For ad verification, check the developer domain listed in the store and the required **domain-root** `/app-ads.txt` separately. A file under a project path alone does not confirm verification.
