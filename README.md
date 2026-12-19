# release-cli
Small CLI Helper to easily make semver tags in git and also merge develop into main branches in the process.

## Installation

Either as dev dependency in the project:

`npm i --save-dev easy-release-cli`

or globally:

`npm i -g easy-release-cli`

## Usage

From the command line: `npx release --help` to print all the options.

For advanced options create any js script, like a gulp file:

```js
// Example: wiring the release flow into a gulpfile with project-specific options
const gulp = require('gulp');
const release = require('./src/release');

gulp.task('release', () =>
    release({
        main: 'master',
        dev: 'develop',
        files: ['package.json', 'app/config/packages/twig.yaml'],
        regExp: /(['"]?version['"]?[ ]*:[ ]*['"]?|^twig:[\S\s]*?version:[ ]*)(\d+\.\d+\.\d+)([\d.-]*)(['"]?)/gmi
    })
);

```

## Local Dev

To have this repo available in npm during development, run this once in the package root:

```bash
npm link
```