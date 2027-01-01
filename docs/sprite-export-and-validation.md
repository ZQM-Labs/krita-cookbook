# Sprite export and validation for 2D game art

A sprite leaves Krita as a file, but it succeeds or fails in the game: at
display size, against real backgrounds, inside a texture atlas, on a screen
with its own color handling. This guide covers the export decisions behind the
first pattern in this cookbook — a transparent lantern sprite whose editable
source is `examples/01-first-sprite/lantern.svg`, with palette and export
variants recorded in `examples/01-first-sprite/palette.json` — and the checks
that catch the defects automated tests cannot see. The repository's Node.js
contract tests validate the source and manifest structure; they do not launch
Krita, rasterize the SVG, or verify exported files, so the visual checks here
are manual gates, not optional polish.

## Source first: keep the editable original

The pattern starts from vector source on purpose. The SVG rasterizes cleanly
at any of the intended output sizes, and the explicit palette in
`palette.json` keeps colors consistent across the art set instead of drifting
by eye from sprite to sprite. Open the SVG in Krita and import or rasterize it
as a 128×128 transparent image, then work on layers above that base. Keep the
original source file untouched and separate from delivery exports; flattening
the only copy of a sprite destroys the ability to fix an edge, recolor a part,
or export a larger variant later. The same rule applies to native Krita
projects: the layered `.kra` file is the source of truth, and every PNG or
WebP is a regenerable artifact. The README records Krita 5.3.4.1 as
fleet-verified as of October 2026 — verify the current version before use,
and expect import dialogs to vary slightly between releases.

Work at or above the largest delivery size. Painting at 32×32 and upscaling
for a 128-pixel variant produces blur that no export setting can undo, while
downscaling from a larger master keeps edges controlled. For pixel-art styles
the rule inverts — author at exact display resolution and scale by integer
factors with nearest-neighbor sampling — so decide which style the game uses
before the first asset, because mixing the two in one art set is immediately
visible to players.

## Transparency and edge quality

Alpha is where sprite exports most often go wrong. A semi-transparent fringe
that looks smooth against Krita's checkerboard can show as a pale halo on a
dark level or a dark outline on a bright sky, because the fringe pixels carry
color blended toward whatever background they were painted against. Check
every exported variant against both a light and a dark background at actual
display size, and zoom in on curved and diagonal edges, where halos
concentrate. When the engine packs sprites into an atlas, transparent borders
matter twice: padding prevents neighboring sprites bleeding into each other
when the GPU filters the atlas, and trimming empty borders saves texture
memory but changes the sprite's anchor point, which gameplay code may depend
on. Agree trimming and padding rules with whoever owns the atlas pipeline
before exporting a set, not after.

Color handling deserves the same explicitness. Export in sRGB for typical
game pipelines unless the project documents another profile, and confirm the
engine interprets the file the same way; a sprite that looks correct in Krita
and washed out or oversaturated in game is usually a profile mismatch, not an
art error. Palette discipline helps here too: sampling colors from the shared
palette file keeps a set coherent, and any new color added during painting
should be recorded back into the palette so the next sprite can reuse it.

## Format and size variants

The pattern's manifest requests PNG at 32, 64, and 128 pixels and WebP at 64
and 128 pixels, all with alpha. Treat that list as a contract to fulfill, not
evidence that the files exist: export each variant, then verify dimensions and
alpha channel on the exported files themselves. PNG is lossless and universally
supported, at larger file sizes; WebP with alpha is typically smaller for
web delivery, but only where the target engine and browser matrix support it,
and lossy WebP settings can dirty flat colors and sharp edges. Choose per
delivery target rather than by habit, and remember that decoded texture memory
depends on pixel dimensions, not compressed file size — a 128×128 sprite costs
the same GPU memory whether the file is 4 KB or 40 KB.

Name variants so the build can find them without guesswork: one base name per
sprite, with size and format expressed consistently, and no version numbers in
delivery filenames unless the pipeline expects them. Stale references to
renamed sprites are a classic source of missing-texture bugs that only appear
in a packaged build.

## Validation sequence

Run the contract tests first (`npm test` in the example directory, Node.js 20
or newer): they verify canvas metadata, transparent-source expectations,
palette consistency, and the export manifest's structure. Then do the checks
the tests cannot. Export every manifest variant from Krita and confirm each
file's dimensions, alpha channel, and color profile. View each variant at
actual display size on light and dark backgrounds, looking for halos, clipped
edges, and silhouette readability — a lantern that reads clearly at 128 pixels
may become an unreadable blob at 32, which is an art-direction decision to make
deliberately, not a surprise to ship. Finally, import the set into the target
runtime, pack it the way the game packs it, and check anchor points, filtering
behavior, and appearance in a real scene on a representative device. This
cookbook establishes no rasterization, file-size, texture-memory, or device
rendering benchmark; those numbers come from your pipeline, measured on your
targets.

## Provenance and licensing

The starter sprite is authored vector geometry with no third-party art. Imported
brushes, textures, fonts, and reference images in real production each carry
their own license and attribution requirements, and some brush or texture
licenses restrict redistribution of the source files even when finished art is
fine to ship. Record origin, license, color profile, and modifications for
every imported asset when it enters the project. Treat imported SVG and image
files, brushes, plugins, and scripts as untrusted: review external references
and embedded content before opening or installing them, and keep private
source artwork out of public fixtures. Repository code and the fixture are
MIT-licensed; Krita and third-party assets retain their own terms.
