# A Good Start

Every word we write shapes how users interact with our product. Thinking carefully about our users is what turns an interface from a cold instruction into an honest exchange. *A Good Start* brings together three essays on how to design that dialogue with our readers. Nicole Fenton examines the words we put inside an interface, Rob Giampietro the pause of hovering before a click, and Chappell Ellison writing as an honest talk with a friend.

## Texts

Each essay uses the same layout and type, with its own line style and shape based on the `+` binding sign:

- [Interface Writing: Code for Humans](interface-writing/index.html), Nicole Fenton (2014): solid line, square (interface)
- [Hover States](hover-states/index.html), Rob Giampietro (2013): dotted line, circle (Hover)
- [If You Are Writing an Essay or a Thesis](essay-thesis/index.html), Chappell Ellison (2016): double line (Essay)

## Structure

Built with HTML and CSS:

- `index.html`: homepage cover, navigation, and colophon
- `favicon.svg`: `+` binding icon with the site colors
- `styles/reset.css`: base CSS reset
- `styles/common.css`: shared variables, typography and layout
- `style.css`: homepage layout and hover states
- `styles/animations.css`: all scroll-driven animations and reduced motion

- `interface-writing/`: essay HTML and CSS
- `hover-states/`: essay HTML and CSS
- `essay-thesis/`: essay HTML and CSS


Stylesheets load in this order: `reset`, `common`, `style` and `animations`.

## Fonts

Loaded from Google Fonts in `styles/common.css` (regular 400 and bold 700, plus italic):

- IBM Plex Sans: body text, headings, navigation and highlights
- IBM Plex Mono: code, definitions, quotes, captions and lists

Text sizes scale from `--size-md` (`1.1rem`) with a `1.25` ratio, with a `62ch` line width  one mobile breakpoint at `42rem`.

## Colors

Defined as variables in `styles/common.css`:

- `#fefefe` (`--color-bg`): background and inverted text
- `#1a1a1a` (`--color-text`, `--color-accent`): text, lines and dark blocks
- `#e6e6e6` (`--color-tint`): hover background, card highlight and bg `.questions`
- `#d4d4d4` (`--color-active`): current page in the navigation

## Favicon

`favicon.svg` mirrors the `+` binding sign and brings together all colors from the palette to remind the reader of main theme through this binding: "A good place to start".
