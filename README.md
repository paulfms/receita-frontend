# Coffee Cupcake Recipe

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-receita-frontend/)

## About

A single-page recipe guides the reader from ingredients to the preparation of coffee cupcakes topped with whipped cream.

## Screenshots across devices

![Coffee Cupcake Recipe · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Coffee Cupcake Recipe · Tablet](./docs/screenshots/tablet.jpg) | ![Coffee Cupcake Recipe · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`index.html`](./index.html) | Contains the recipe image, ingredient list, and preparation sequence in reading order. |
| [`style.css`](./style.css) | Controls the reading width, typography, spacing, and background. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-receita-frontend/blob/67d4b1c0e792398b10af257294dbde2a0241e268/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Scroll from the recipe photo to the ingredients and preparation steps. Compare the reading width on a phone and on desktop.
