# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Themes: Catppuccin (Frappé, Macchiato and Mocha, each with Latte), Tokyo Night, One, Gruvbox, Solarized, Night Owl, GitHub, Ayu, Material Theme
- Shared Sass base (`_base.scss`) so a new theme only needs its colors

### Changed

- Darkened faint light-mode highlight colors, including Nord's, to at least 3:1 contrast
- Brightened Material's dark-mode answer text, deck name and tags to match the main text color

### Fixed

- Bold and italic web font files declared an invalid `wofff2` format
- Misspelled `system-ui` font fallback

## [0.1.3] - 2023-01-15

### Fixed

- Fixed deck names wrapping to next line (thanks to @AnubisNekhet)
- Fixed cards without tags not showing proper deck breadcrumbs (thanks to @AnubisNekhet)

## [0.1.2] - 2023-01-05

### Fixed

- Fixed long code lines not wrapping to next line (#10)

## [0.1.1] - 2022-05-24

### Fixed

- Fixed tags not wrapping to next line (#7)

## [0.1.0] - 2022-05-20

### Added

- [THEME] - Nord
- [THEME] - Dracula
- [FEATURE] - Breadcrumbs to current deck
- [FEATURE] - Preference to align text in the card
- More CSS custom properties
- Download links to custom fonts
- SCSS files for themes

### Changed

- Complete rewrite of templates and themes for better customizability and maintainability
- Templates now use [BEM convention](http://getbem.com/) for class names

### Fixed

- Fix card not center-aligning on AnkiDroid
- Fix tables not colouring properly

[unreleased]: https://github.com/pranavdeshai/anki-prettify/compare/0.1.3...main
[0.1.3]: https://github.com/pranavdeshai/anki-prettify/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/pranavdeshai/anki-prettify/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/pranavdeshai/anki-prettify/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/pranavdeshai/anki-prettify/releases/tag/0.1.0
