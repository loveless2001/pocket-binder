# Pocket Binder

A Pokémon TCG binder that runs entirely in your browser. Photograph one card, or up to 9 at once, confirm the matches, and they go into pockets.

**Open it: https://loveless2001.github.io/pocket-binder/**

- Photos are matched on your device and never leave it. Scanning needs a browser with WebGPU and downloads about 87 MB the first time.
- Your collection is saved only in your browser. Export a file or a link now and then to keep a copy.

This repository holds the built site only. `db/` contains card names and compact numeric fingerprints of card artwork, not the pictures. Card data comes from [TCGdex](https://tcgdex.dev); pictures load from [pokemontcg.io](https://pokemontcg.io), Scrydex and TCGdex. Recognition uses [DINOv2](https://github.com/facebookresearch/dinov2).

An unofficial fan project, not affiliated with or endorsed by Nintendo, The Pokémon Company, Creatures or GAME FREAK.
