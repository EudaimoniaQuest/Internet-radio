# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Application

No build step required. Open `index.html` directly in any modern browser:

```
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

There are no dependencies, no package manager, no server required, and no test suite.

## Architecture

The entire application lives in a single file: `index.html`. It is structured in three sections within that file:

- **CSS** (lines ~8–31): Inline `<style>` block. Dark theme (`#111` background, `#eee` text, `#222` form elements).
- **HTML** (lines ~34–55): A static shell — search input, two `<select>` dropdowns (genre, artist), play/favourite/random buttons, an `<audio>` element, and a `<textarea>` for the broken-link log.
- **JavaScript** (lines ~57–1713): All logic embedded in a single `<script>` block.

### JavaScript Structure

**Data layer:** A `genreData` object at the top of the script block holds all 12 genres (Rock, Soul, Country, Blues, Electronic, Folk, Classical, Pop, Hip Hop, Heavy Metal, New Wave, Jazz) and their ~376 artist entries. Each entry is:

```js
{ name: "Artist Name", url: "http://streaming.exclusive.radio/er/<slug>/icecast.audio" }
```

**State:** Two `localStorage` keys persist across sessions:
- `favourites` — JSON array of artist names the user has starred.
- `brokenLinks` — newline-separated log of broken streaming URLs.

Both keys are read with try/catch guards around `JSON.parse` to handle corrupted storage gracefully.

**Initialization:** A single `DOMContentLoaded` listener wires up all event handlers and populates the genre dropdown.

**Core functions:**
| Function | Purpose |
|---|---|
| `updateArtistList()` | Repopulates the artist `<select>` for the chosen genre, marking favourites with ⭐ |
| `searchArtists()` | Filters across all genres in real time; disables genre picker during search |
| `playStation()` | Sets `audioPlayer.src` and calls `.play()`; catches errors silently |
| `toggleFavourite()` | Adds/removes the selected artist from `localStorage.favourites` |
| `pickRandom()` | Picks a random artist from the current genre list and calls `playStation()` |
| `logBrokenLink()` | Appends the current URL and timestamp to `localStorage.brokenLinks` |
| `copyBrokenLog()` | Copies the log textarea to clipboard; gives brief button-text feedback instead of `alert()` |
| `clearBrokenLog()` | Empties `localStorage.brokenLinks` and clears the textarea |

## Key Conventions

**Adding or editing stations:** Edit the `genreData` object inside `index.html`. Each genre is a key whose value is an array of `{ name, url }` objects. Avoid duplicate genre keys — the second definition silently overwrites the first (this bug was already fixed once; the Pop genre previously existed twice).

**Favourites and search interaction:** The artist dropdown stores names with a leading `⭐ ` prefix for favourited artists. Any code that compares or strips names must account for this prefix. `searchArtists()` strips it before matching.

**No `alert()` calls:** User feedback is delivered by temporarily mutating button text, not via blocking dialogs.

**Streaming URLs:** All stations use `exclusive.radio`'s Icecast service. The URL pattern is `http://streaming.exclusive.radio/er/<artist-slug>/icecast.audio`. Not all slugs are active — the broken-link log exists to track dead URLs.
