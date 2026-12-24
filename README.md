# Minerva

Check out the [Minerva website](https://www.minerva.im/) for tutorials, example Minerva Stories and frequently asked questions about Minerva.

We also published a paper describing Minerva Story and Author: 
Hoffer et al., (2020). Minerva: a light-weight, narrative image browser for multiplexed tissue images. _Journal of Open Source Software_, 5(54), 2579, https://doi.org/10.21105/joss.02579 .

## Minerva Repository Structure

### Minerva Story
The GitHub Pages site build is stored at [minerva-story](https://github.com/labsyspharm/minerva-story). The source code for the minified bundle is stored at [minerva-browser](https://github.com/labsyspharm/minerva-browser).

### Minerva Author
The Python Flask server along with automated testing is stored at [minerva-author](https://github.com/labsyspharm/minerva-author). The React UI is stored at [minerva-author-ui](https://github.com/labsyspharm/minerva-author-ui)

## Running Minerva Story

### Clone repository

```bash
git clone git@github.com:labsyspharm/minerva-story.git
cd minerva-story
```

### Install npm

Download and install [Node.js for your platform](https://nodejs.org/en/).

Install `npx` to run the `http-server`:

```bash
npm install -g npx
```

### Run local server

In the project folder, run command:
```bash
npx http-server -p 8000
```

Open browser to localhost:8000

## Try waypoint autoplay

Open the story sidebar and select **Autoplay**. The colorectal example moves
from the introduction to **Multimodal Lensing** and then **Multimodal**. Set
the number of seconds per view (1–600, default 5) and check **Loop** to
repeat. The viewer allows up to three extra seconds for the image to settle.
Use **Pause** or Escape to stop. Moving the image or choosing another
waypoint also pauses the tour.

## Updating the viewer

The example loads the checked-in production bundle. To test a change from
[minerva-browser](https://github.com/labsyspharm/minerva-browser), check out
the two repositories side by side. From the minerva-story directory, run

```bash
(cd ../minerva-browser && pnpm install --frozen-lockfile && pnpm run build)
cp ../minerva-browser/build/bundle.js minerva-browser-bundle.js
cp ../minerva-browser/build/bundle.js.LICENSE.txt .
```

Reload the local server and check playback before committing the bundle and
its license notices together.
