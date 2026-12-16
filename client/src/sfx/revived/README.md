# Revived BWR audio provenance

This directory contains audio-only assets imported from BonziWORLD Revived
(BWR). The assets retain their paths relative to their source `www`
directories:

- `/tmp/bwr/build/www` (421 audio files)
- `/tmp/bwr/src/www` (5 audio files)
- `/tmp/bwr/server/cart_warning_single.wav`

Where a source-tree filename collided with an already imported build-tree
filename, both files were retained without overwriting either one. The
source-tree copy uses the `--src` suffix (`bye--src.mp3`, `clap--src.mp3`,
and `jump_off--src.mp3`).

`LICENSE` is the BWR MIT License (Copyright 2020 MrPaperSonic). Individual
bundled third-party media files may have separate authorship, licensing, or
provenance; this copy does not assert that the BWR MIT License supersedes
those terms.

The Community Edition click sound is intentionally outside this directory at
`client/src/sfx/ui-click.mp3`. It was imported from
`/tmp/bwce/web/www/sfx/click.mp3` (BonziWORLD Community Edition).

The public Community Content browser indexes these audio files through
`client/src/community-manifest.js`; it is read-only and preserves this
directory's source-relative paths.