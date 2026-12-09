# Christmas Quick Draw — Rohan's Web

A standalone Christmas drawing game inspired by the structure and interaction design of Google Santa Tracker's Speed Sketch scene.

## Run it
Open `index.html` from a web server (GitHub Pages works). TensorFlow.js and the DoodleNet model/labels load from public CDNs, so an internet connection is required.

## Included
- Splash screen, helper elf, Robby drawing robot, speech bubble, whiteboard, drawing tools, timed rounds and results gallery.
- Festive drawing prompts, mouse/touch/stylus support and responsive layouts.
- Browser-side recognition using DoodleNet, a TensorFlow.js model trained on the Google Quick, Draw! dataset.

## Recognition
DoodleNet predicts from the 345 Quick, Draw! categories. Some Christmas prompts use the closest supported category (for example, stocking → sock and bauble/wreath → circle). Recognition is approximate and is not Google's private production Quick, Draw! engine.

## Attribution
This is an unofficial Rohan's Web adaptation. The selected SVG illustrations in `assets/` and the Speed Sketch visual direction are from Google's Santa Tracker Speed Sketch folder:
https://github.com/google/santa-tracker-web/tree/main/static/scenes/speedsketch

Google Santa Tracker is licensed under Apache License 2.0. See:
https://github.com/google/santa-tracker-web/blob/main/LICENSE

DoodleNet: https://github.com/yining1023/doodleNet
Google Quick, Draw! dataset: https://github.com/googlecreativelab/quickdraw-dataset
