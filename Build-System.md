# Build System

The project builds with Grunt (`grunt ~0.4.5`). Tasks are defined in `Gruntfile.js`, with per-task config in `grunt/*.js`.

## Prerequisites

- Node.js and npm (CI uses Node 0.10)
- `grunt-cli` (`npm install -g grunt-cli`)
- For retina flag sprites: `evenizer` (`npm install -g evenizer`) and ImageMagick
- Then `npm install`

## Tasks

| Task | Runs | Purpose |
| --- | --- | --- |
| `grunt build` | `img`, `sass`, `js`, `jasmine` | Build everything before a commit. |
| `grunt img` | `responsive_images:retina`, `exec:evenizer`, `responsive_images:regular`, `sprite` | Build flag images and sprites. |
| `grunt js` | `template:js1`, `template:js2`, `jshint`, `uglify`, `replace:one..four` | Build the JavaScript. |
| `grunt examples` | `template` | Regenerate `examples/gen/*.html`. |
| `grunt travis` | `jasmine` | CI test run (`npm test`). |
| `grunt version` | `bump-only`, `js`, `bump-commit`, `shell:publish` | Bump version in the manifests, rebuild headers, commit, tag, push. |

`grunt-contrib-watch` is configured to rebuild JS and CSS when `src/js/**` or the SCSS files change.

## JavaScript pipeline

1. `template:js1`: render `intlTelInput.js.ejs` with the package version into `tmp/versioned.js`.
2. `template:js2`: embed that plugin plus `data.js` into `wrapper.js.ejs`, giving `tmp/wrapped.js`.
3. `jshint`: lint `src/js/**/*.js` and `tmp/wrapped.js` (`laxcomma` enabled for `data.js`).
4. `uglify`: write a beautified `build/js/intlTelInput.js` and a minified build, both with a version banner.
5. `replace:one..four`: shorten private method names in the minified output.

## CSS

`sass:main` compiles `src/css/intlTelInput.scss` to compressed `build/css/intlTelInput.css`. `sass:demo` builds `build/css/demo.css`.

## Rules

Edit files under `src/` only, then run `grunt build` and commit the regenerated `build/` output. If `exec:evenizer` fails, run `ulimit -S -n 2048` first.
