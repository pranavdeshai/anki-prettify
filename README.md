# Prettify

Collection of customizable Anki flashcard templates with modern and clean themes.

## Support development

### This version

The new color palettes are maintained by [@graves4336](https://github.com/graves4336). If you like them, please [star this repository](https://github.com/graves4336/anki-prettify-2.0) and [follow me on GitHub](https://github.com/graves4336). Donations are welcome too:

<a href="https://www.buymeacoffee.com/graves4336"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=graves4336&button_colour=FFDD00&font_colour=000000&font_family=Bree&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" /></a>

### Original author

Prettify was created by [@pranavdeshai](https://github.com/pranavdeshai): see the [original repository](https://github.com/pranavdeshai/anki-prettify). You can support the original author by

- Starring the [original project](https://github.com/pranavdeshai/anki-prettify)
- Following [@pranavdeshai](https://github.com/pranavdeshai) on GitHub
- [Buying them a coffee](https://www.buymeacoffee.com/pranavdeshai)
- Donating on [Ko-fi](https://ko-fi.com/pranavdeshai)

![Prettify Cover](res/images/prettify-cover.png)

# Contents

- [Support development](#support-development)
- [About](#about)
- [Features](#features)
- [Themes](#themes)
- [Instructions](#instructions)
- [Add-on support](#add-on-support)
- [Compatibility](#compatibility)
- [Requirements](#requirements)
- [Plans for future](#plans-for-future)

## About

Designed all the way from scratch, the goal is to make flashcards much more interesting to look at and reduce distractions, all while preserving the robust functionality Anki offers or even improving upon it.

## Features

### Responsive design

Supported on desktop, mobile and web!

![Responsive design](res/images/prettify-responsive.png)

### Image expansion to card width on hover

![Image expansion 1](res/gifs/images-1.gif)

### Image expansion to screen width on click

![Image expansion 2](res/gifs/images-2.gif)

### Tags for quick context

![Tags](res/gifs/tags.gif)

### Breadcrumbs to current deck

![Breadcrumbs](res/images/breadcrumbs.png)

### More useful features

- Dark and light themes
- Customizable color palettes
- Preferences for tweaking styles
- Fast rendering using CSS with minimal JavaScript

## Themes

Every theme follows Anki's day and night modes, except Dracula, which is dark only. Click a cover to see more screenshots.

| Theme | Download | Font |
| --- | --- | --- |
| [![Minimal cover](res/images/minimal-cover.png)](themes/minimal/README.md) | [Minimal](themes/minimal/prettify-minimal.apkg)<br>[Screenshots](themes/minimal/README.md) · [CSS](src/styles/css/minimal.css) | [Inter](https://rsms.me/inter/) |
| [![Nord cover](res/images/nord-cover.png)](themes/nord/README.md) | [Nord](themes/nord/prettify-nord.apkg)<br>[Screenshots](themes/nord/README.md) · [CSS](src/styles/css/nord.css) | [Rubik](https://fonts.google.com/specimen/Rubik) |
| [![Dracula cover](res/images/dracula-cover.png)](themes/dracula/README.md) | [Dracula](themes/dracula/prettify-dracula.apkg)<br>[Screenshots](themes/dracula/README.md) · [CSS](src/styles/css/dracula.css) | [Source Sans Pro](https://fonts.google.com/specimen/Source+Sans+Pro) |
| [![Catppuccin Frappé cover](res/images/catppuccin-frappe-cover.png)](themes/catppuccin-frappe/README.md) | [Catppuccin Frappé](themes/catppuccin-frappe/prettify-catppuccin-frappe.apkg)<br>[Screenshots](themes/catppuccin-frappe/README.md) · [CSS](src/styles/css/catppuccin-frappe.css) | [Inter](https://rsms.me/inter/) |
| [![Catppuccin Macchiato cover](res/images/catppuccin-macchiato-cover.png)](themes/catppuccin-macchiato/README.md) | [Catppuccin Macchiato](themes/catppuccin-macchiato/prettify-catppuccin-macchiato.apkg)<br>[Screenshots](themes/catppuccin-macchiato/README.md) · [CSS](src/styles/css/catppuccin-macchiato.css) | [Inter](https://rsms.me/inter/) |
| [![Catppuccin Mocha cover](res/images/catppuccin-mocha-cover.png)](themes/catppuccin-mocha/README.md) | [Catppuccin Mocha](themes/catppuccin-mocha/prettify-catppuccin-mocha.apkg)<br>[Screenshots](themes/catppuccin-mocha/README.md) · [CSS](src/styles/css/catppuccin-mocha.css) | [Inter](https://rsms.me/inter/) |
| [![Tokyo Night cover](res/images/tokyo-night-cover.png)](themes/tokyo-night/README.md) | [Tokyo Night](themes/tokyo-night/prettify-tokyo-night.apkg)<br>[Screenshots](themes/tokyo-night/README.md) · [CSS](src/styles/css/tokyo-night.css) | [Inter](https://rsms.me/inter/) |
| [![One cover](res/images/one-cover.png)](themes/one/README.md) | [One](themes/one/prettify-one.apkg)<br>[Screenshots](themes/one/README.md) · [CSS](src/styles/css/one.css) | [Inter](https://rsms.me/inter/) |
| [![Gruvbox cover](res/images/gruvbox-cover.png)](themes/gruvbox/README.md) | [Gruvbox](themes/gruvbox/prettify-gruvbox.apkg)<br>[Screenshots](themes/gruvbox/README.md) · [CSS](src/styles/css/gruvbox.css) | [Inter](https://rsms.me/inter/) |
| [![Solarized cover](res/images/solarized-cover.png)](themes/solarized/README.md) | [Solarized](themes/solarized/prettify-solarized.apkg)<br>[Screenshots](themes/solarized/README.md) · [CSS](src/styles/css/solarized.css) | [Inter](https://rsms.me/inter/) |
| [![Night Owl cover](res/images/night-owl-cover.png)](themes/night-owl/README.md) | [Night Owl](themes/night-owl/prettify-night-owl.apkg)<br>[Screenshots](themes/night-owl/README.md) · [CSS](src/styles/css/night-owl.css) | [Inter](https://rsms.me/inter/) |
| [![GitHub cover](res/images/github-cover.png)](themes/github/README.md) | [GitHub](themes/github/prettify-github.apkg)<br>[Screenshots](themes/github/README.md) · [CSS](src/styles/css/github.css) | [Inter](https://rsms.me/inter/) |
| [![Ayu cover](res/images/ayu-cover.png)](themes/ayu/README.md) | [Ayu](themes/ayu/prettify-ayu.apkg)<br>[Screenshots](themes/ayu/README.md) · [CSS](src/styles/css/ayu.css) | [Inter](https://rsms.me/inter/) |
| [![Material cover](res/images/material-cover.png)](themes/material/README.md) | [Material](themes/material/prettify-material.apkg)<br>[Screenshots](themes/material/README.md) · [CSS](src/styles/css/material.css) | [Inter](https://rsms.me/inter/) |

## Instructions

### Installation

#### Direct download (Recommended)

- Click on link in the above table to download the deck with the specific theme.

- Download [`prettify.apkg`](prettify.apkg) to install all the themes in one master deck.

- To download decks for specific note type, choose the note type folder from the `notetypes` directory under the theme directory. (`themes/THEME/notetypes/NOTETYPE`)

> **Note**: Download links to accompanying fonts to themes are provided above. Refer to [Anki Manual - Installing Fonts](https://docs.ankiweb.net/templates/styling.html#installing-fonts) for instructions.

#### Manual method

Source code (templates and themes) is located in the [`src`](src) directory.

1. Create a new note type (See [Adding a note type](https://docs.ankiweb.net/editing.html#adding-a-note-type))
2. Click on `Cards` in browser mode
3. Copy the contents of `NOTETYPE-front.html` and `NOTETYPE-back.html` (from [`templates`](src/templates/default/) directory) into the _Front_ and _Back_ templates of the note type where
4. Copy the content of `THEME.css` (from [`css`](/src/styles/css) directory) into the _Styling_ section where THEME is the name of the theme
5. You can now use the new note type in your collection!

### Usage

1. Download the deck package
2. Open Anki and click on `Import File` (`⋮` -> `Import` in AnkiDroid)
3. Select the downloaded file
4. The new note type(s), `THEME-NOTETYPE` should be created automatically
5. Use the note type(s) or [clone](https://docs.ankiweb.net/editing.html#adding-a-note-type) to adapt to your needs

### Update

To update to the latest version of Prettify (themes/note types), just download the required decks again.

> **Warning**: The already existing templates and styles will be _overwritten_ once you import the deck with updated content. To avoid any loss of edits, it is highly recommended that you use clones of the downloaded note types. (Refer to [Anki manual - Adding a note type](https://docs.ankiweb.net/editing.html#adding-a-note-type) for instructions on cloning a note type).

## Add-on support

The following add-ons are currently supported

- [Clickable Tags](https://ankiweb.net/shared/info/1739176371)
- [Edit Field During Review (Cloze)](https://ankiweb.net/shared/info/385888438)

> **Note**: Add-ons are optional and not necessary. The templates work as expected _with or without_ the add-ons.

## Compatibility

Tested on

- **Desktop**: Anki 2.1.49+ (Mac)
- **Mobile**: AnkiDroid 2.15+
- **Browsers** (AnkiWeb): Chrome (97.0.4692.71+), Safari (15.0+)

> **Note**: Although tested on relatively newer versions of Anki, all the themes should work as expected with all versions of Anki 2.1+.

## Requirements

- Anki 2.1 or higher (should work with Anki 2.0)

## Plans for future

- [x] ~~New theme~~
- [ ] Documentation
- [ ] "Type in the answer" note type
- [ ] Out of the box support for popular note types (E.g. AnKing note types)
- [x] ~~More themes!~~
