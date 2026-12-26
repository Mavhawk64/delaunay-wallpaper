# Delaunay Wallpaper

A self-contained, single-file HTML/JS live wallpaper: a field of wandering
points continuously re-triangulated with a Delaunay triangulation, rendered
as flat-shaded low-poly facets fading from gray to black. Built for use with
[WallpaperMachine](https://wallpapermachine.app/) (or any wallpaper tool that
can load a live HTML page), as a recreation of
[ScottyRAnderson/Delaunay-Triangulation](https://github.com/ScottyRAnderson/Delaunay-Triangulation)
(the original Unity project) with a rendering style matched to a previously
saved static wallpaper (`delaunay_triangles.jpg`).

## Usage

Open `delaunay-wallpaper.html` directly in a browser, or load it into a wallpaper
app as a wallpaper source. No build step, no network access needed at runtime -
the only dependency ([d3-delaunay](https://github.com/d3/d3-delaunay), ISC
license) is vendored inline in the file.

To preview a different colour preset without editing the file, append a hash
with the preset name, e.g. `delaunay-wallpaper.html#Sunset`.

### macOS - WallpaperMachine

Open [WallpaperMachine](https://wallpapermachine.app/) and drag
`delaunay-wallpaper.html` onto it (or `open -a WallpaperMachine
delaunay-wallpaper.html` from a terminal), then set it as your active
wallpaper.

### Windows - Wallpaper Engine

`project.json` at the repo root is a standard Wallpaper Engine web-wallpaper
manifest (`type: "web"`, pointing at `delaunay-wallpaper.html`, with
`preview.jpg` as its thumbnail). To use it:

1. Copy this whole folder to Wallpaper Engine's `projects/myprojects/`
   directory (inside your Wallpaper Engine install/Steam library folder), or
   open Wallpaper Engine's editor and use *Open Directory* pointed at this
   folder.
2. It'll show up in your local Wallpaper Engine library as "Delaunay
   Wallpaper" - select it like any other wallpaper.

`visibility` in `project.json` is set to `"private"`; change it to `"public"`
only if you intend to publish it to the Steam Workshop.

## Presets

Ported 1:1 from the original project's `DisplayPreset` ScriptableObjects:
`Ocean`, `Aqua`, `White&Black`, `Sunset`, `Sunrise`, `Blank`, `MurkyGreen`,
`BlackAndGray` (default), `MurkyPurple`. Edit `DEFAULT_PRESET` in
`delaunay-wallpaper.html` to change the default.

## Rendering notes

Each triangle is flat-shaded using the same vertical-gradient formula as the
original project's shader (`TriangulatedShader.shader`), plus a small
per-triangle brightness jitter (seeded from the triangle's point identities,
not its draw order, so a facet's shade stays stable across frames except
when the triangulation topology actually changes near it) to produce the
faceted "crystal" look of the reference wallpaper.
