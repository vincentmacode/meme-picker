# Pumpkin's Purrfect Meme Picker

Pick how you're feeling and get a matching cat meme. You can choose still images or animated GIFs only. It's built with plain HTML, CSS and JavaScript modules: no frameworks, no dependencies and no build step.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?logo=javascript&logoColor=black)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen)
[![Live demo](https://img.shields.io/badge/demo-live-00C7B7?logo=netlify&logoColor=white)](https://purfect-meme-picker.netlify.app/)

[Live demo](https://purfect-meme-picker.netlify.app/) · [Features](#features) · [Getting started](#getting-started) · [How it works](#how-it-works) · [Contributing](#contributing) · [License](#license)

**▶ [Try it live at purfect-meme-picker.netlify.app](https://purfect-meme-picker.netlify.app/)**. There's nothing to install: open the link and start picking.

[![The Meme Picker with a list of emotions, an animated-GIFs-only checkbox and a Get Image button](docs/screenshot.png)](https://purfect-meme-picker.netlify.app/)

---

## Table of contents

- [Features](#features)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Customisation](#customisation)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Features

- **Nine emotions:** moody, insomniac, confused, sad, dominant, happy, relaxed, hungry and scared.
- **Built from the data:** the emotion list is generated from the tags in `data.js`, so a new tag shows up automatically, with no duplicates.
- **Random picks:** each click shows a random cat that matches the emotion, out of 28 images.
- **GIFs-only filter:** tick **Animated GIFs only** to limit the choice to animated memes.
- **Clear selection:** the chosen emotion is highlighted.
- **Pop-up viewer:** the meme opens in a modal with a close button.
- **Zero dependencies:** static files and native ES modules.

## Getting started

### Prerequisites

- A current web browser.
- [Python 3](https://www.python.org/) or [Node.js](https://nodejs.org/), to run a local web server.

> [!IMPORTANT]
> Opening `index.html` directly (a `file://` URL) won't work. The app loads `script.js` as an ES module and imports `/data.js` from the site root. Browsers only allow that over HTTP, so serve the folder with one of the commands below.

### Installation

```bash
git clone https://github.com/vincentmacode/meme-picker.git
cd meme-picker
```

There is nothing to install. The repository is about 38 MB, because it includes the GIFs.

### Running locally

Run one of these commands from the project folder:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open <http://localhost:8000> for Python, or the URL that `serve` prints.

## Usage

Open the [live demo](https://purfect-meme-picker.netlify.app/), or run it locally (see [Getting started](#getting-started)). Then:

1. Choose an emotion from the list.
2. Optionally tick **Animated GIFs only**.
3. Click **Get Image**.
4. Click **X** to close the meme, then pick again.

## Project structure

```text
meme-picker/
├── index.html        # Markup: header, emotion list, GIF filter, button and modal
├── styles.css        # Layout, highlight and modal styles
├── script.js         # ES module: renders the options, filters and shows a meme
├── data.js           # ES module: the catsData array (emotion tags, isGif, image, alt)
├── images/           # Cat memes (JPEG and GIF), plus Pumpkin's header photo
├── docs/
│   └── screenshot.png
├── LICENSE
└── README.md
```

## How it works

**Data.** `data.js` exports `catsData`, an array of objects like this:

```js
{
    emotionTags: ["hungry", "sad"],
    isGif: true,
    image: "confused.gif",
    alt: "A cat looking hungry",
}
```

**Rendering the options.** On load, `getEmotionsArray()` collects every unique tag. `renderEmotionsRadios()` then turns them into radio buttons. A `change` listener highlights the selected option.

**Picking a meme.** When you click **Get Image**:

1. `getMatchingCatsArray()` filters `catsData` to the selected emotion, and to `isGif: true` if the GIF box is ticked.
2. `getSingleCatObject()` picks one match at random.
3. `renderCat()` puts the image in the modal, using its `alt` text, and shows the modal.

## Customisation

To add a meme:

1. Put the image in `images/`.
2. Add an object to `catsData` in `data.js` with its `emotionTags`, `isGif`, `image` file name and `alt` text.

A new tag in `emotionTags` appears in the emotion list automatically.

## Deployment

The app is deployed on **Netlify** at <https://purfect-meme-picker.netlify.app/>.

The app is fully static, so any static host works.

`script.js` imports `/data.js` with a path that starts at the site root. That means:

- **Netlify** (used for the live demo), **Vercel** and **Cloudflare Pages** work as-is, because the app is served from the root of its own domain.
- **GitHub Pages project sites** (`https://<your-username>.github.io/meme-picker/`) need one change first: in `script.js`, change `'/data.js'` to `'./data.js'`.

## Roadmap

These are known limitations and ideas for improvement:

- [ ] Handle **Get Image** with no emotion selected. It currently throws an error in the console and nothing happens.
- [ ] Show a message when nothing matches, for example a new emotion tag with no GIFs while **Animated GIFs only** is ticked.
- [ ] Use a relative import (`./data.js`), so the app works from any sub-path.
- [ ] Close the modal by clicking outside it or pressing `Escape`.
- [ ] Compress the GIFs, or convert them to video, to shrink the 38 MB `images/` folder.
- [ ] Make the modal fit small screens. It's a fixed 420 × 490px.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request that describes what changed and why.

Please keep the project dependency-free. Only add images you have the right to share, and give each one meaningful `alt` text.

## Acknowledgements

- The project is based on the **Pumpkin's Purrfect Meme Picker** project from [Scrimba](https://scrimba.com/).

## License

The code in this project is licensed under the [MIT License](LICENSE).

The cat images and GIFs in `images/` are third-party content and aren't covered by this license. They belong to their respective owners.
