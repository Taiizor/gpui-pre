# Differences from the published gpui-pre-windows 0.3.16

This directory is the `gpui-pre-windows` 0.3.16 crate as published on crates.io (the commit before the one that adds this file), with one
change in `src/window.rs`. Nothing else differs from the published crate, and the `gpui-pre` crate at the root of this repository is
not touched by it.

## What changes

The Windows drop target (`WindowsDragDropHandler`) accepted only `CF_HDROP`, so a link dragged from a browser was refused. Now:

- `DragEnter` keeps the `CF_HDROP` path as it is. When the data has no `CF_HDROP` but has `CF_UNICODETEXT`, it reads the text (at most
  4096 UTF-16 units, up to the first NUL), trims it, and accepts it only when it is one line that starts with `http://` or `https://`
  (ASCII case-insensitive) and is at most 2048 bytes. It then answers `DROPEFFECT_COPY` when the drag source allows a copy, and delivers
  `FileDropEvent::Entered` with `ExternalPaths` holding that address as its one entry. Any other text, or a source that allows no copy,
  is `DROPEFFECT_NONE`, as before.
- The handler remembers whether the drag was accepted, so `DragOver` and `Drop` answer `DROPEFFECT_NONE` for a refused drag (they
  answered `DROPEFFECT_COPY` for every drag before).
- `Drop` emits `FileDropEvent::Submit` as before.

An application that takes the drop must tell an address from a file path itself: a Windows file name cannot start with `http://` or
`https://`.

## Why

The drop code is in this crate, not in `gpui-pre`, and the published crate has no event for dropped text. Carrying the address as the
one entry of `ExternalPaths` needs no new event type and no change to `gpui-pre`.

## Re-applying

The change is one file. For another gpui-pre-windows version, apply the same change to its `src/window.rs`.
