# USB Vault for the TI-84 Evo — installer site

Static site that stages the **USB Vault** home-screen tile onto a TI-84 Evo
straight from the browser (Web Serial or WebUSB, Chrome/Edge), then walks the
user through the on-calculator steps.

* `index.html` — installer, on-device instructions, how it works, troubleshooting
* `files.html` — every file of the project zip, readable online
* `usb-vault-evo-v0.0.5-tile.zip` — the project zip (download)

## Build

The pages are generated; nothing is fetched from the network at runtime.
The generator, the protocol vectors and the transcript test live next to the
project sources: `build_site.py`, `stage_ref.py`, `test_evo.mjs`.

## Verification

`evo.js` is a port of the project's Python stager (itself based on
rEVOluTIon's installer and Evo-Programming's `evo_usb.py`). It is checked
against the Python code on every primitive (920+ byte-level vectors) and on
the complete staging flow (82 packets, identical wire transcript). The
browser transport layer itself still needs hardware validation — if the
page misbehaves, the zip's `python stage.py` is the proven path.

## Licence

The resident, the installer and the Python stager derive from
[rEVOluTIon](https://github.com/Adamkadaban/rEVOluTIon) (GPL-3.0) and are
distributed under the same licence. The complete corresponding source ships
in the zip and is readable on `files.html`.
