> [!IMPORTANT]
> **This plugin has moved to [supernote-plugins](https://github.com/vincentaravantinos/supernote-plugins/tree/main/scribble).**
> Development continues there, and new versions will be published on
> [its releases page](https://github.com/vincentaravantinos/supernote-plugins/releases), tagged `scribble-vX.Y.Z`.
> Versions released up to December 2026 stay available here.

# Scribble

Erase Supernote handwriting the way you do on paper: scrub back and forth over
the strokes you want gone, lift the pen, and they disappear — along with the
scribble itself. No lasso, no button; it reacts to the gesture.

![Scribble in action](docs/demo.gif)

## Install

1. Download `scribble.snplg` from the
   [latest release](https://github.com/vincentaravantinos/scribble/releases/latest).
2. Copy it to your Supernote (any folder).
3. On the device: **Settings → Plugins → Install plugin →** select
   `scribble.snplg` **→ Install**.

## How to use

- **Erase:** scribble a **zig-zag** back and forth over the strokes you want to
  remove (a few quick passes), then lift the pen. The crossed strokes and the
  scribble both vanish.
- **Undo:** changed your mind? Tap the device **Undo** button — everything comes
  back.
- **First erase asks for permission.** The first time you scribble to erase,
  Supernote will ask for permission to let Scribble read the page — required
  by the plugin system to find what you're erasing. Allow it once ("Always
  allow") and you won't be asked again.

That's the whole plugin. There's nothing to open or configure.

### What counts as a scribble

Only a **zig-zag** — a quick back-and-forth in one consistent direction — is
recognized. Deliberately **not** recognized (so they don't fire by accident):

- a **single strikethrough** line through a word (not enough back-and-forth),
- an **X / cross-out** (two strokes / two directions, not one consistent zig-zag).

To erase, scribble in a zig-zag.

### Good to know

- **Normal writing is safe.** A scribble goes one consistent back-and-forth
  direction; handwriting — including cursive — goes many directions, so it won't
  trigger an erase. A rare misread is still possible — that's what Undo is for.
- **Erase always goes through.** Whatever a scribble selects, however much that
  is, it deletes — there's no size cutoff or cancellation. If it ever takes more
  than you wanted, use Undo.

## Limitations

- The device can only delete via a rectangular selection, so an erase is bounded
  by the crossed strokes' bounding box — a stroke sitting *fully inside* that box
  can be removed too. It's always reversible with Undo.
- One continuous scribble per gesture (pen-down to pen-up). If you lift mid-way,
  each piece is judged on its own.
- Slower on very dense pages — to find what a scribble crosses, the plugin reads
  the whole page (a cost the Supernote SDK charges per page, not per selection),
  and only when you actually scribble.
- **Portrait only.** In landscape the Supernote shows a split half-page where the
  erase can't run reliably, so a scribble there just shows a brief notice and does
  nothing. Use the plugin in portrait orientation.
- **Some devices/firmware don't delete.** On a few firmwares the device accepts
  the delete (the strokes flash out) but then restores them — nothing is actually
  erased. This is a device-side bug reported to Ratta; the plugin works on A5X,
  Nomad, and others.

## Build from source

```
./buildPlugin.sh
```

Bundles the React Native JS, packages `PluginConfig.json` + assets into a
`.snplg`, and (with a device connected) pushes it via adb. See `CLAUDE.md` for the
development workflow and `SPEC.md` for the behaviour specification.
