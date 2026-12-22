# Random manga for MangaVibe

A [MangaVibe](https://github.com/ivokolarov0/manga-vibe) plugin for when you can't decide what to read next.

**Random** on the library page (next to Filter and Sort; on phones just its shuffle icon), or in the
**Sidebar**'s column on wide screens, opens a series picked at random from the library shown: the library you
picked, never a locked one. Its page then has **Pick another**, to pick again without going back. A series
picked lately comes up again only once the others are used up.

![The library page with the Random button](random_manga/shots/library.webp)

## Settings

In **Settings → Plugins → Random manga**:

- **Exclude read manga** (on by default): series whose reading status is *Completed* are left out.
- **Exclude dropped manga** (on by default): series whose reading status is *Dropped* are left out.

The reading status is the one the series page shows: the one you picked, or else worked out from what you've
read. When the settings leave nothing to pick, it says so. Each person picks by their own reading status.

## Install

It was part of MangaVibe before. **If you had it on, MangaVibe installs it by itself when it updates**, with
your settings.

Otherwise, in MangaVibe: **Settings → Plugins → Get more → Random manga → Install**. Or by hand: copy the
`random_manga/` folder from the newest release's source zip into the `plugins` folder of your data folder, then
**Settings → Plugins → Reload plugins**.

A MangaVibe that still has it built in doesn't need this one.

**Updating:** MangaVibe offers a new version in **Settings → Plugins** when one is released.

**To publish a version:** raise `version` in `random_manga/__init__.py`, push it, then create a release tagged
`v<version>` (e.g. `gh release create v1.1.0 --generate-notes`).

## Tests

With a MangaVibe checkout next to this repo (`../manga-vibe`, or set `MANGAVIBE_DIR`):

    ..\manga-vibe\.venv\Scripts\python -m pytest        (Windows)
    ../manga-vibe/.venv/bin/python -m pytest              (Linux/macOS)

## Licence

MIT.
