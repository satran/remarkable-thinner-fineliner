# Thinner Medium Fineliner for reMarkable

A small [XOVI](https://github.com/asivery/xovi) patch that makes the Fineliner's **Medium** size thinner, for anyone who finds the stock one too thick.

| Fineliner button | Stock size | With this patch |
|---|---|---|
| Thin | 1 | 1 |
| **Medium** | **2** | **1.5** |
| Thick | 3 | 3 |

Other pens are not changed. No gesture is needed: tap **Medium** in the pen menu as usual.

## Compatibility

| Device | reMarkable OS | Status |
|---|---|---|
| Paper Pro Move | 3.29.1.0 | Working |

Other devices and OS versions are untested. The patch depends on the internals of the reMarkable interface, so an OS update can break it.

## Before you start

> [!WARNING]
> **Use at your own risk.** I am not responsible for any damage this patch or these instructions cause, including a malfunctioning or unusable tablet, lost data or a voided warranty. It comes with no warranty of any kind; see sections 15 and 16 of the [license](LICENSE).

This is an unofficial modification. It is not affiliated with or supported by reMarkable.

You need developer mode for SSH access. **Enabling developer mode can erase the tablet**, so make sure your documents are synced or backed up first, and read reMarkable's warnings.

## Dependencies

On the tablet:

| Dependency | Tested version | Purpose |
|---|---|---|
| [XOVI](https://github.com/asivery/xovi) | 0.3.3 | Loads extensions into the reMarkable interface |
| [qt-resource-rebuilder](https://github.com/asivery/rm-xovi-extensions/tree/master/qt-resource-rebuilder) | 19.0.1 | Applies `.qmd` patches |

Both can be installed with the [Vellum](https://vellum.delivery) package manager. Once Vellum is set up:

```sh
vellum add xovi qt-resource-rebuilder
```

The patch is [hashed](https://github.com/asivery/qmldiff#hashing): names from reMarkable's code are written as numbers. qt-resource-rebuilder translates them back using a `hashtab` file in `/home/root/xovi/exthome/qt-resource-rebuilder/`, which must match your OS version. If it is missing, or you have updated the OS since creating it, rebuild it on the tablet with `/home/root/xovi/rebuild_hashtable`.

On your computer you only need `ssh` and `scp`.

## Install

Connect the tablet by USB. Its address is then `10.11.99.1`, and the SSH password is shown on the tablet in its software license information.

From the folder containing this repository, copy the patch to the tablet:

```sh
scp -O finelinerThinMedium.qmd root@10.11.99.1:/home/root/xovi/exthome/qt-resource-rebuilder/
```

Restart the interface with extensions loaded:

```sh
ssh root@10.11.99.1 /home/root/xovi/start
```

Then open a notebook, select the Fineliner and tap **Medium**. A pen already set to Medium stays at size 2 until you tap the button.

If the change is gone after rebooting the tablet, run the `start` command again.

## Uninstall

```sh
ssh root@10.11.99.1 'rm /home/root/xovi/exthome/qt-resource-rebuilder/finelinerThinMedium.qmd && /home/root/xovi/start'
```

Tap **Medium** again to go back to size 2.

## Troubleshooting

To restart the interface without any extensions:

```sh
ssh root@10.11.99.1 /home/root/xovi/stock
```

If you report a problem, include your device model, OS version and any other `.qmd` patches you have installed.

## Choosing a different size

To read or edit the patch, first [unhash it](#testing-against-a-new-os-version). It uses `1.5` in two places in [finelinerThinMedium.qmd](finelinerThinMedium.qmd): where the size is applied, and where the menu recognises it as Medium (`menuThickness`). Change both to the same value. Only `1.5` has been tested.

## How it works

The patch changes two files of the reMarkable interface as it loads. Nothing is permanently modified.

- `DocumentView.qml`: when Medium is tapped with the Fineliner, applies 1.5 instead of 2.
- `WritingTool.qml`: treats 1.5 as Medium, so the button stays highlighted, the heading reads correctly and the size is not reset.

## Testing against a new OS version

[qmldiff](https://github.com/asivery/qmldiff) can apply the patch on your computer to QML files extracted from your own tablet:

```sh
qmldiff apply-diffs --hashtab <hashtab> <qml-root> <output-folder> finelinerThinMedium.qmd
```

Here `<hashtab>` is a copy of the file from your tablet. To turn the patch back into readable names, or to hash it again after editing, run the following. Both commands change the file in place.

```sh
qmldiff hash-diffs -r <hashtab> finelinerThinMedium.qmd
```

```sh
qmldiff hash-diffs <hashtab> finelinerThinMedium.qmd
```

A clean run shows that the patch still finds its targets. It does not show that it behaves correctly on the tablet. reMarkable's QML files are not included in this repository.

## Credits

- [asivery](https://github.com/asivery) for XOVI, qt-resource-rebuilder and qmldiff.
- [xovi-qmd-extensions](https://github.com/alefaraci/xovi-qmd-extensions) by alefaraci, whose Gestik extension showed that half-step pen sizes are possible.

## License

GPL-3.0-only. See [LICENSE](LICENSE).
