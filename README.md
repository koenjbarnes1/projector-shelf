# Projector shelf

A personal watch shelf for an Android projector, built to be used with a remote.

- Anime and Other tabs with what you're watching and your list
- Real posters, backdrops and details from AniList (anime) and TVMaze (TV)
- Finished tab with stats, and a Characters tab for favourites
- Suggestions based on your watch history and ratings
- Watch history, and no playback: it's a catalogue and tracker

It's a single `index.html` with no build step. It's served with GitHub Pages, and the projector app opens that page, so changes pushed here show up on the projector the next time it opens.

Your list is stored on the device. Optionally it syncs to `shelf.json` in a private repository (default `koenjbarnes1/projector-shelf-data`) using a fine-grained access key with Contents read/write on that repository only, so it can also be read and edited from elsewhere. Edits there show up in the app within about a minute.
