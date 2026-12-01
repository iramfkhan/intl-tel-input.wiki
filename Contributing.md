# Contributing

Contributions are welcome. This repo is a fork of [jackocnr/intl-tel-input](https://github.com/jackocnr/intl-tel-input); upstream's [contributing guide](https://github.com/jackocnr/intl-tel-input/blob/master/.github/CONTRIBUTING.md) applies.

## Workflow

1. Fork and clone.
2. Install tooling: Node, npm, `grunt-cli`, `evenizer`, ImageMagick (for sprites). Run `npm install`.
3. Change files under `src/` only.
4. Run `grunt build` and make sure the specs pass.
5. Commit source **and** regenerated `build/` output, then open a pull request.

See [Build System](Build-System) and [Testing](Testing). Use the issue template in `.github/ISSUE_TEMPLATE.md` when filing issues.

## Tips

- New option: add it to `defaults`, document it in [Options](Options), add a spec in `src/spec/tests/options/`, and a README entry.
- New private method: add a short-name pattern in `grunt/replace.js` (see [Architecture](Architecture)).
- Changing country data: update `totalCountries` / `totalDialCodes` in `src/spec/helpers/helpers.js`.

## Attributions

Flags from region-flags, country data from mledoze/countries, formatting and validation from libphonenumber, IP lookup via ipinfo.io.
