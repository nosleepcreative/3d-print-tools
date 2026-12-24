# Cardholder Mold Builder

A single-page browser tool that designs a 3D-printed mold set for a
wet-molded leather cardholder. Enter your cards, leather and stitching, and it
gives you the mold parts, drawings, patterns and build steps.

![The builder, showing a 3D preview of the finished case](preview.jpg)

## Use it

**[Open the Cardholder Mold Builder](https://nosleepcreative.github.io/3d-print-tools/cardholder-mold/)**, or download
`index.html` and open it in a browser. There is nothing to install or build.

A downloaded copy still needs the internet for the Printed molds view, 3MF
export and part labels, which load libraries from a CDN.

Projects and settings are saved in your browser, separately for the web version
and a downloaded copy. Clearing the browser's site data deletes them.

## What's in it

- **3D preview**: the finished case closed, open or exploded, plus a
  step-by-step guide to using the mold.
- **Printed molds**: the parts laid out on their print plates.
- **Drawings**: plan view and true-scale half section.
- **Specs & checks**: sizes, and warnings when a setting won't work.
- **Build list**: what to cut, print and buy, with flat patterns.

## Defaults

10 credit cards (ID-1, 85.6 × 53.98 × 0.76 mm), long edge first, in 1.8 mm
Minerva vacchetta, with a flap and snap.

## Downloads

- **Mold for slicer (.zip)**: a 3MF, a specs text file and product images
- **Plug only (.3mf)**
- **OpenSCAD source (.scad)**, without the debossed labels
- **1:1 paper patterns**
- **Settings and results (.json)**

The 3MF is a Bambu Studio project with two plates, using printer and filament
settings from a Bambu Lab X2D setup:

| Plate | Parts | Settings |
|---|---|---|
| Strong | Base plate + plug, pressure frame | 0.20 mm layers, 4 walls, 25% gyroid |
| Draft | Guides, back template, plug only | 0.28 mm layers, 3 walls, 15% infill |

Each part is debossed with the label text (or project name) and export date.

## How the plug is sized

The plug is the inside of the pocket, so the design works outward from the card
stack. Draft and the rounded top edge make the pocket narrower higher up. The
planner widens the plug's base so the top card still has its side clearance.

## Credits

Technique inspired by Leathercraft Berlin's
[Wet Moulded Leather Cigarette Case](https://www.youtube.com/watch?v=kdLM0ge-Zdo).
Uses [Manifold](https://github.com/elalish/manifold),
[opentype.js](https://github.com/opentypejs/opentype.js) and Roboto.
