# Databend

A databending glitch-art studio for photos and video, built as a tribute to the discontinued iOS app Databender (Brandon Barber, 2013). Pixels are read as raw bytes and audio, then corrupted, sorted, moshed and displaced through a rack of effect units.

**Live app:** https://hal54.github.io/databend/
On iPhone, open it in Safari and choose Share → Add to Home Screen to run it full-screen like an app.

Everything runs locally in the browser. Nothing you open is uploaded.

## Features

- **Rack of 38 units**, stacked in any order, each with bypass, re-roll, duplicate, reset, blend modes, shadow/highlight masks and band regions
- **Glitch:** real JPEG file corruption (flip, insert, delete, swap bytes; scan data or quantisation tables), PNG scanline corruption, JPEG generation loss, wrong-format misreads (planar, interleaved, YUV, byte swap), the WordPad line-ending trick, hex find-and-replace and bit operations
- **Sort:** pixel sort by brightness, hue, saturation or channel; tear bands; macroblock shuffle, melt and chroma stripes
- **Swell:** ripple, wave and stride (wrong row width)
- **Sonify:** the Audacity databend, done live. Echo, reverb, phaser, filter, bitcrush, distort and reverse on the byte stream, read as μ-law or 8-bit, by rows or columns, per channel
- **Animate:** Turbulence displacement with 34 procedural noise types named after Cinema 4D's Noise shader, all looping seamlessly
- **Motion:** codec mosh (real WebCodecs encode, corrupt, decode), block mosh, feedback trails, slit-scan, stutter
- **Overlay:** blob tracking boxes, labels, connectors and a frame HUD
- **Color:** Databender's classic filters plus RGB shift, channel swap, dither (1-bit, halftone, Game Boy, CGA), phosphor glow and X-ray
- **LFOs** on every slider (sine, triangle, saw, square, random, noise), snapped to whole cycles so loops are seamless
- **Presets**, random racks, mutate, saved racks and copyable rack codes, undo and redo
- **Export** PNG, JPG, MP4 (frame-accurate, with the original audio where the browser can encode AAC) and GIF; animated loops from still images

## Project layout

- `index.html`: the complete app (single self-contained file)
- `manifest.webmanifest`, `icons/`: home-screen install

## Browser support

Built and tested in desktop Chrome. MP4 export uses WebCodecs, available in current Chrome, Edge and Safari 16.4+; other browsers fall back to real-time recording. Safari's handling of deliberately corrupted JPEGs and of Codec mosh has not been verified.

## Credits

- Inspired by Databender by Brandon Barber
- MP4 muxing: [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) by Vanilagy (MIT), loaded from jsDelivr
- GIF encoding: [gifenc](https://github.com/mattdesl/gifenc) by Matt DesLauriers (MIT), loaded from jsDelivr
- 4D simplex noise after Stefan Gustavson's public-domain implementation
- Noise type names follow Maxon's Cinema 4D Noise shader. Maxon's code is not public; each type here is an independent approximation of the described look built from open techniques (simplex, value noise, Worley, sparse convolution, Musgrave fractals, domain warping)

This project is not affiliated with or endorsed by Brandon Barber or Maxon. Cinema 4D is a trademark of Maxon Computer GmbH.
