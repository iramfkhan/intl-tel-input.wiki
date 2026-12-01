# intl-tel-input Wiki

**intl-tel-input** (v8.4.8) is a jQuery plugin for entering and validating international telephone numbers. It adds a flag dropdown to any `<input>`, detects the user's country, shows a country-specific placeholder, and provides formatting and validation methods.

This repository is a fork of [jackocnr/intl-tel-input](https://github.com/jackocnr/intl-tel-input). License: MIT.

## Contents

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Install, include CSS/JS, first initialisation |
| [Options](Options) | Every initialisation option, type and default |
| [API Reference](API-Reference) | Public methods, static methods, events |
| [Architecture](Architecture) | Source layout, plugin lifecycle, country data, utils script |
| [Build System](Build-System) | Grunt tasks and how `build/` is produced |
| [Testing](Testing) | Jasmine specs and how to run them |
| [Examples](Examples) | Generated example pages |
| [Troubleshooting](Troubleshooting) | Common layout and form-submission problems |
| [Contributing](Contributing) | Dev setup and contribution workflow |

## Features

- Auto-select the user's country via IP lookup
- Country-specific example-number placeholder
- Keyboard navigation and type-to-search in the dropdown
- Phone number extension handling
- National or international number entry; `getNumber` returns standardised E.164
- Full validation with specific error types
- Retina flag sprites
- Many init options and public methods

## Browser support

Chrome, Firefox, Safari, IE 8+, Chrome Android, Mobile Safari, IE Mobile.

## Quick links

- Upstream: https://github.com/jackocnr/intl-tel-input
- Demo: `demo.html` in the repo root
