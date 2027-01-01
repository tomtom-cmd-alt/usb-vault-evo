# USB Vault for the TI-84 Evo — installer site

Static site that stages the **USB Vault** home-screen tile onto a TI-84 Evo
straight from the browser (Web Serial or WebUSB, Chrome/Edge), then walks the
user through the on-calculator steps.

* `index.html` — installer, on-device instructions, how it works, troubleshooting
* `files.html` — every file of the project zip, readable online
* `usb-vault-evo-v0.0.6-tile.zip` — the project zip (download)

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

GPL-3.0 (the full text is in `LICENSE`). The resident, its installer and the
Python stager in the zip derive from
[rEVOluTIon](https://github.com/Adamkadaban/rEVOluTIon),
which is GPL-3.0, so they are distributed under the same licence; this site's
own code carries it too. The complete corresponding source ships in the zip
and is readable on `files.html`.

The Kermit/CBOR protocol layer (`evo.js`) is a port of Evo-Programming's
[`evo_usb.py`](https://github.com/Evo-Programming/evo_usb_py), which is used
here with thanks and attribution; that repository ships no licence file.
