# Wobble Type

**Live site: [vosibop.github.io/wobble-type](https://vosibop.github.io/wobble-type/)**

A playful kinetic typography tool. Type some words, pick any Google Font, choose your colours, and export bouncy, wobbly type animations as GIF or MP4.

<p align="center"><img src="assets/demo.gif" width="360" alt="The words WOBBLE, TYPE and BOING bouncing in turn, each on its own colour"></p>

## What it does

**Motion**
- Letters stretch to fill the frame, and their widths trade places on every beat with a springy overshoot
- Three motion styles: Jelly, Bounce and Wave
- Sliders for wobble, bounciness, speed, lean and weight pulse
- Reveal word by word or letter by letter; each text pops in, wobbles, then squishes out

**Words and type**
- Separate texts with commas (`LAGOS, ACCRA, BALI`) to play them as a sequence, each with its own colours
- Auto wrap reflows the words to suit the frame's shape
- The full Google Fonts catalogue (about 1,900 families), with search, categories and a random pick
- Weight and thickness sliders

**Colour**
- A colour wheel, brightness slider and hex input, plus preset swatches
- The type colour is set automatically to a complement or a brighter version of the background, or you can pick your own
- Shuffle recolours everything (press `S`), and a swap button switches type and background

**Canvas and export**
- 1:1, 4:5, 9:16, 16:9 or "Fit text", or drag the frame's handles to any size
- GIF export: a solid or transparent background, one loop or exactly 10 seconds, at 480, 720 or 1080 px
- MP4 export: up to 1920 px at 30 or 60 fps

## Run it locally

It's a static site with no build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server
```

Then visit `http://localhost:8000`.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and code |
| `fonts.js` | The Google Fonts catalogue: family names, categories and weights |
| `assets/demo.gif` | The preview at the top of this page, exported from the tool |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Browser support

The tool works in any modern browser. MP4 export uses WebCodecs, which Chrome, Edge and recent Safari support. Other browsers record the video in real time instead and may save a WebM.

## Credits

Designed by Richard Nosa Okunoghae. GIF encoding uses [gifenc](https://github.com/mattdesl/gifenc) and MP4 muxing uses [mp4-muxer](https://github.com/Vanilagy/mp4-muxer), both loaded from a CDN. Fonts come from [Google Fonts](https://fonts.google.com).
