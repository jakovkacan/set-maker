# Set Maker

An Android app for planning DJ sets as a graph instead of a flat playlist. Collect songs from Spotify, SoundCloud and your own files, then connect them on a canvas where one track can lead to several possible next ones.

## Features

- **Search** Spotify, SoundCloud and local files, and save songs to your library
- **Previews** in the library, search and editor, with progress shown on the album cover
- **Graph editor:** pan and zoom a canvas of songs and transitions
  - add a song after, between or beside others
  - branch into alternatives, then join the branches again
  - drag to swap or insert songs, or drop them on the bin to delete
- **Sets** with a name and cover image
- **Settings:** five themes, preview volume, and a clean-up for songs not used in any set

## Example

A set that adapts to the crowd: two routes out of the opener that meet again for the closer.

```
              ┌──► Deep track ────┐
Opener ───────┤                   ├──► Closer
              └──► Peak-time hit ─┘
```

Each song is a node and each arrow a directed edge, so the same song can appear more than once in a set.

## Screenshots

<!-- Placeholders. Add each file, then replace its path with ![caption](path). -->

| Editor | Branching set | Song picker |
|:---:|:---:|:---:|
| `docs/screenshots/editor.png` | `docs/screenshots/branches.png` | `docs/screenshots/song-picker.png` |
| A set on the canvas | A split that joins again | Adding a song from the library |

| Search | Library | Sets |
|:---:|:---:|:---:|
| `docs/screenshots/search.png` | `docs/screenshots/library.png` | `docs/screenshots/sets.png` |
| Results with a preview playing | Saved songs from all sources | Sets with covers |

A short GIF of a drag to swap or delete would show the editor best: `docs/screenshots/editor.gif`.

## Tech stack

Kotlin · Android Views with ViewBinding · Jetpack Compose (editor canvas) · Material 3 · SQLite behind ContentProviders · Retrofit · Media3 ExoPlayer · Coil

Requires Android 8.1 (API 27) or newer.

## Getting started

1. Create API credentials in the [Spotify](https://developer.spotify.com/dashboard) and [SoundCloud](https://developers.soundcloud.com/) developer portals.
2. Add them to `local.properties` in the project root. The file is gitignored; keep it that way.

   ```properties
   SPOTIFY_CLIENT_ID=...
   SPOTIFY_CLIENT_SECRET=...
   SOUNDCLOUD_CLIENT_ID=...
   SOUNDCLOUD_CLIENT_SECRET=...
   ```

3. Open the project in Android Studio and run it, or build from the terminal:

   ```bash
   ./gradlew installDebug
   ```

The credentials are only defined for the **debug** build type, and they are compiled into the app, so don't distribute a build that contains them.

## Project structure

```
app/src/main/java/hr/jkacan/setmaker/
├── activities/, fragments/   screens and bottom sheets
├── editor/                   Compose canvas
│   ├── composables/          nodes, edges, delete zone
│   ├── gestures/             drag, long press, pan and zoom
│   └── layout/               graph layout and hit detection
├── data/                     SQLite repositories and ContentProviders
├── services/                 Spotify, SoundCloud and local files
└── models/                   songs, sets, nodes and edges
```

## Known limitation

Spotify previews are read from Spotify's public embed page because the app doesn't get them from the API. They may stop working if that page changes.
