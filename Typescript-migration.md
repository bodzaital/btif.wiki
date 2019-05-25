## Building

Explore the validity of using gulp to automate building (e.g. compile TypeScript to JavaScript, Sass to CSS, and copy the compiled files to an organized structure).

## Order of files

### Core

`app.js`, `configuration.js`, `helpers.js` will be moved to a `ts-src` folder. Issue: correct linking within `index.html`, where should the `ts-dist` folder be (see: Building).

### Frames/Themes

Same as the core: a `theme-src` folder that's compiled to a `theme-dist`, which is copied to a build folder.

### Scenes

Leave it up to the user. No change.