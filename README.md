# `printed`

A simple Canvas API to generate self-contained PDF/SVG/HTML documents suitable for print.

`printed` provides an immediate graphical context API for drawing vectorial content inside a multi-page PDF, HTML or SVG.
It is intended to provide a barebones API, and need text-aware APIs on top of it. 

Its API is similar to the HTML5 Canvas 2D API.

_The ultimate goal would be to generate technical documentation or user manuals with it, but for that you 
would need a text layout library._


## Features

- [x] **TrueType and OpenType font embedding** in order to have fully reproducible vectors
- [x] PDF 1.4 output
- [x] SVG 1.1 output
- [x] HTML5 output through SVG embedding

[See features of the 2D renderer...](https://github.com/p0nce/printed/blob/master/canvas/printed/canvas/irenderer.d)

## Goals

- Simplicity
- Reproducibility
- Common denominator API, support many vectorial formats before being a rich API.


## How to add as DUB dependency

With dub.sdl:
```
dependency "printed:canvas" version="~>2.0"
```

With dub.json:
```json
     "dependencies": { "printed:canvas": "~>2.0" }
```

## Changelog

**v2.0** 29 Nov 2026
   - `.save`/`.restore` now restore previous stroke style, fill style,
     line width, dash pattern, and transformation matrix in SVG.
     Previously it was just transformation matrix.
     SVG and PDF output are still inconsistent on this.
   - Clarification for future updates that a change to SVG or PDF 
   output, even for bug fixing, may often be dangerous and is a 
   breaking change. Since reporting tools tends to be maintained
   infrequently, and the bugs need visual inspection.

**v1.4** Sep 4 2026
  - Now depends on `filesystem` instead of `standardpaths`. This can 
    create subtle bugs that changing the order in which fonts are 
    returned, if those fonts are themselves ill-parsed.

**v1.3** Jul 19 2022
  - Remove dependency upon dplug.graphics
  - Add dependency upon gamut

**v1.2** Feb 13 2022
  - `printed` suitable to convert basic markdown to PDF.