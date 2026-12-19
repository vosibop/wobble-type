# Wobble Type

**Live site: [vosibop.github.io/wobble-type](https://vosibop.github.io/wobble-type/)**

A playful kinetic typography tool. Type some words, pick any Google Font, choose your colours, and export bouncy, wobbly type animations as GIF or MP4.

<p align="center"><img src="assets/demo.gif" width="360" alt="LAGOS rising in and fading out, ACCRA spinning in and wiping away, and BALI stretching in, each on its own colour"></p>

## What's new in V2: transitions

Every text in a sequence now has its own way of coming in and going out.

- **Combos:** 12 hand-picked enter and exit pairs, each with a live preview: Classic, Squish & Sink, Rise & Fall, Drop & Float, Swipe Through, Stack & Squish, Spin & Pop, Soft Pop, Typewriter, Flip Book, Clean Wipe and Bloom. One tap sets the entrance, the exit and what moves
- **Shuffle combos** gives every text a random combo, so a shuffle always looks good
- **Fine-tune:** for full control, open "Fine-tune enter and exit" to pick each side separately

- **12 transitions** for entering and leaving: Squish, Pop, Up, Down, Left, Right, Fade, Spin, Stretch, Flip, Wipe and None
- **Per text:** pick a text in the Transitions section and give it its own enter and exit, so `LAGOS, ACCRA, BALI` can rise in, spin in and wipe in
- **Stretch** stacks the words, one per line, and grows them up from the bottom. With Words, the first word fills the frame, then each next word grows in underneath and squeezes the ones above until they share the frame. Full text rises as one block, and Letters grows each letter in turn. On exit it plays in reverse
- **Applies to:** for each text, choose whether its transitions move the full text at once, word by word, or letter by letter (None plus Letters gives a typewriter). It follows the Each text / All texts switch
- **Each text or all texts:** give every text its own pair, or switch to "All texts" to use one pair throughout. Switching back keeps each text's own picks
- Choosing a transition replays that moment in the preview, and GIF and MP4 exports include every transition

A single text set to None in and None out loops without leaving, as in V1.

## What it does

**Motion**
- Letters stretch to fill the frame, and their widths trade places on every beat with a springy overshoot
- Three motion styles: Jelly, Bounce and Wave
- Sliders for wobble, bounciness, speed, lean and weight pulse
- Each text comes in, wobbles, then leaves, using the transitions you pick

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
- Letters stretch down to the lowest tail on their line, so a Q or J doesn't leave a gap under the other letters (on by default, under Canvas)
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
