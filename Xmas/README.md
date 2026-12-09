# Christmas Quick, Draw!

A festive drawing game for Rohans Web.

## Recognition technology

- Uses TensorFlow.js in the browser.
- Loads the 345-category DoodleNet TensorFlow.js model, a community model trained using Google's Quick, Draw! dataset.
- Uses Google's public Quick, Draw! drawing dataset as the source of the model's training examples. Dataset information: https://github.com/googlecreativelab/quickdraw-dataset
- Model project and model files: https://github.com/yining1023/doodleNet

**Important:** this is not Google's private live Quick, Draw! game engine or a Google-hosted recognition API. It is a separate TensorFlow.js model trained on Google's public Quick, Draw! data. The model is downloaded from the upstream project when the game opens. Drawings are processed locally in the browser and are not uploaded by this game.

## Play

Open `index.html` in a web server or publish the repository with GitHub Pages. The game lives at:

`https://<your-github-pages-domain>/Quickdraw/Xmas/`

The model needs an internet connection on first load. TensorFlow.js and the model are loaded from public CDNs.

## Credits

- Google Creative Lab — Quick, Draw! dataset (50 million drawings, 345 categories). Dataset license: CC BY 4.0.
- yining1023 — DoodleNet model trained on the Quick, Draw! dataset.
- TensorFlow.js — in-browser machine learning runtime.
