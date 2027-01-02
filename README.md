<h1 align="center">Dune</h1>

<p align="center"><em>Warm theme with waves between sections and moving sliders: for home, decor, beauty and crafts.</em></p>

<p align="center">
  <a href="https://github.com/jenexio/dune-theme/releases/latest/download/dune-theme-1.4.1.zip"><img alt="Download" src="https://img.shields.io/badge/download-dune--theme--1.4.1.zip-b5532c?style=flat-square"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-1.4.1-2b211b?style=flat-square">
  <img alt="Languages" src="https://img.shields.io/badge/languages-FR%20%C2%B7%20EN%20%C2%B7%20AR-2b211b?style=flat-square">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-2b211b?style=flat-square">
</p>

![Dune: home page on a computer](.github/screens/desktop.png)

| Phone | Arabic | Product page |
|:---:|:---:|:---:|
| <img src=".github/screens/phone.png" width="250" alt="Dune on a phone"> | <img src=".github/screens/arabic.png" width="250" alt="Dune in Arabic on a phone"> | <img src=".github/screens/product.png" width="380" alt="Dune: product page"> |

A theme for [Jenexio](https://jenexio.com) stores, written in Liquid. It works without theme JavaScript:
sliders, menus, gallery, zoom and cart run on the platform's built-in behaviour.

## At a glance

| | |
|---|---|
| **Made for** | Home, decor, beauty, crafts and gifts. |
| **Colours** | <img alt="background #faf5ee" title="background #faf5ee" src="https://img.shields.io/badge/background-%23faf5ee-faf5ee?style=flat-square"> <img alt="surface #f1e6d6" title="surface #f1e6d6" src="https://img.shields.io/badge/surface-%23f1e6d6-f1e6d6?style=flat-square"> <img alt="text #2b211b" title="text #2b211b" src="https://img.shields.io/badge/text-%232b211b-2b211b?style=flat-square"> <img alt="accent #b5532c" title="accent #b5532c" src="https://img.shields.io/badge/accent-%23b5532c-b5532c?style=flat-square"> |
| **Fonts** | Source Serif 4 and DM Sans · Arabic: El Messiri and IBM Plex Sans Arabic |
| **Corners** | 4 px |
| **Product page** | Picture beside the words: the gallery stays in view while the words scroll |

## Home page

In this order; each one can be moved, hidden or removed in « Personnaliser »:

| Section | What it does |
|---|---|
| **Dune slider** | Words rise one line after the other while the picture climbs in beside a slow sun; a wave closes the band. |
| **Product rail** | Products in a sideways row that scrolls by touch or trackpad, the second picture shown on hover. |
| **Story** | The shop's words with a picture and a badge that turns slowly. |
| **Categories** | The shop's categories as tiles. |
| **Floating reviews** | Customer reviews on a wavy sand band, cards that float gently. |
| **Newsletter** | E-mail sign-up, checked in the browser and on the server. |

The slider takes the store's slides (Marketing → Slides). When there are fewer slides than its setting
« Fill up to this many slides with the newest products », it adds the newest products, so it is never empty. Product pictures are always shown whole, never cut by a shape.

## Every other page

- **Product:** the gallery stays in view while the words scroll; gallery with zoom, option swatches, price and stock left per option, quantity, « Buy now » and « Order on WhatsApp ».
- **Category and search:** product grid, result count, « Sort by » and a price range; the new list comes in place, without a new page.
- **Cart:** a panel at the side of the page and a full page, quantities and totals worked out by the server.
- **About, contact and « page not found ».**
- **Forms:** contact and newsletter are checked in the browser before sending and again on the server; each field shows its own message.
- **Languages:** French, English and Arabic, the whole layout mirrored for Arabic.

## Install

1. Download [`dune-theme-1.4.1.zip`](https://github.com/jenexio/dune-theme/releases/latest/download/dune-theme-1.4.1.zip).
2. In Jenexio: **Online store → Themes → Add a theme → Import a zip**.
3. Open **Personnaliser** to set the colours, fonts and sections, then **Publish**.

## Change the code

The files at the root of this repository are the theme:

```
assets/      base.css (shared by the Jenexio themes) and theme.css (Dune's own look)
config/      settings and their default values
layout/      the page frame
locales/     words in French, English and Arabic
sections/    one file per section; Dune's own ones start with « dune- »
snippets/    small parts used by the sections
templates/   which sections each page shows
```

Edit them in Jenexio's code editor, or here, then zip these folders and import the zip again.

## Changes

**1.4.1**

- The messages to the customer (« The cart has been updated »…) and the cookie banner wear the theme’s style: a light capsule, and a sand drawer with a round top. Six models of each, every detail can be changed in « Customize » → Theme settings.
- « Cookie settings » at the foot of every page: a visitor can change the choice at any time, as the privacy policy says.
- A product with a single photo shows it at its full size when the small pictures are set at the side.
- A long store name or a wide logo fits the top bar of every phone.

**1.4.0**

- The shop, category and search pages have « Sort by » and a price range. The new list comes in place, without a new page; each of the two can be hidden in « Customize ».
- « Only 3 left » is said of the options chosen (size, colour…), and the quantity stops at what is left of them.
- « You may also like » shows the other products of the category again: it stayed empty for a product that has a category.
- On a dark background the store’s logo stays readable: in white when it is see-through, on a light plate when the picture has a background of its own.

**1.3.0**

- The cart icon opens a panel at the side of the page: photo, chosen options (size, colour…), quantity, total, checkout. Four designs, seven ways to open, every detail can be shown or hidden in « Customize » → Header → Cart.
- Any block can be added to the header.

**1.2.1**

- On a phone the new-arrivals rail and the story band sit closer, without a large empty gap.

**1.2.0**

- Hero titles are no longer cut at the bottom; the price line is a plain rule.
- The turning badge is left out in Arabic, where letters cannot follow a circle.
- Pictures in this README come from a demo store with products of the theme's own trade.
- Arabic: sale badges read « -20% », words are never pulled apart by letter spacing, and English titles keep their word order.
- The « In stock » green stays readable on dark and light colours.

**1.1.0**

- Its own product page layout.
- Product pictures shown whole everywhere (cards, product page, cart).
- Arabic on phones: the page no longer gets wider than the screen.
- Clearer README with every section explained.

**1.0.0**

- First version.

## Licence

MIT — see [LICENSE](LICENSE).
