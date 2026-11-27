# AGENTS.md

Context for agents working on this repository. User-facing instructions are in [README.md](README.md).

## Project

One XOVI `.qmd` patch, `finelinerThinMedium.qmd`, that makes the reMarkable Fineliner's Medium button set thickness 1.5 instead of 2. Licensed GPL-3.0-only. The repository is meant to be public.

Confirmed working by the owner on a Paper Pro Move (`reMarkable Chiappa`), OS 3.29.1.0, XOVI 0.3.3, qt-resource-rebuilder 19.0.1.

## Rules

- Do not write to, install on, or restart the tablet unless the user asks. Reading over SSH (`root@10.11.99.1`, USB) is how the research was done.
- `xochitl.conf` and Wi-Fi config on the tablet hold secrets. Read only the specific keys needed.
- Never commit reMarkable's binary, extracted QML, the `hashtab`, device config or personal details.
- Keep the README's compatibility table to combinations that were really tried.

## How the interface handles pen size

- Tool id `17` is the current Fineliner (`Finelinerv2`).
- Stock button sizes are 1, 2 and 3. The stored pen thickness accepts fractions.
- The pen menu's `PenThicknessModel` and the `penThicknessSelected(thickness : int)` signals use integers. Passing 1.5 through a signal would truncate it, so the remap happens where `DocumentView.qml` assigns `activePen.thickness`.
- `ensureSelection()` in `WritingTool.qml` resets sizes the model considers invalid. The patch passes it `menuThickness`, which presents 1.5 as 2.
- `menuThickness` also drives the button highlight and both section headings (column and row menu layouts).

## Patched files

| Resource path | Change |
|---|---|
| `/qml/device/view/documentview/DocumentView.qml` | `onPenThicknessSelected` |
| `/qt/qml/xofm/libs/toolbar/qml/WritingTool.qml` | `menuThickness`, `ensureSelection`, `selected`, headings |

The committed patch is in qmldiff's hashed form, made with the OS 3.29.1.0 `hashtab`. Keep it hashed: do not commit a readable copy or paste reMarkable's code into the repository. Comments are not hashed.

To edit it, copy it outside the repository, unhash with `qmldiff hash-diffs -r <hashtab> <copy>`, edit, then hash again with `qmldiff hash-diffs <hashtab> <copy>`. Both change the file in place. Unhashing turns `//` comments into `/* */`.

## Verifying a change on the computer

1. In a temporary directory outside the repository, copy `/usr/bin/xochitl` and `/home/root/xovi/exthome/qt-resource-rebuilder/hashtab` from the tablet (`scp -O`).
2. Extract the QML. Most files are zstd frames embedded in the binary: scan for magic `28 b5 2f fd`, run `zstd -dc` from each offset and keep output containing `import` lines. Some are zlib streams.
3. Extracted files have no names. `DocumentView.qml` is the one containing `onPenThicknessSelected` and `id: documentViewTools`. `WritingTool.qml` is the one with `objectName: "penMenu"`. Place them at the resource paths above.
4. The `hashtab` lists the resource paths: after the header, records are an 8-byte hash, a 4-byte big-endian length and the string.
5. Build [qmldiff](https://github.com/asivery/qmldiff) with `cargo build --release --locked`.
6. Run `qmldiff apply-diffs --hashtab <hashtab> -c <qml-root> <out> <absolute path to the .qmd>`.
7. qmldiff reformats its output. To see only real changes, also apply a no-op patch (a `TRAVERSE` of each root object with an empty body) and diff the two outputs. Check that every intended line changed.

A clean apply does not prove on-device behaviour.

## Device notes

- Patches live in `/home/root/xovi/exthome/qt-resource-rebuilder/`.
- `/home/root/xovi/start` restarts the interface with extensions; `/home/root/xovi/stock` restarts it without.
- The tablet's shell is BusyBox: use `head -n 3`, not `head -3`.

## Background

[alefaraci/xovi-qmd-extensions](https://github.com/alefaraci/xovi-qmd-extensions) (GPL-3.0) was used as reference. Its `gestik.qmd` changes pen size in 0.5 steps with gestures. It is not part of this project and no local copy is kept.
