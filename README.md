# Tenzi za Rohoni – Toleo Jipya: Remote Content

This **public** repository is the live content source for the **Tenzi Toleo Jipya**
Android app (package `com.tenzi.toleo.jipya`, v2.7+). The app reads these files
directly from GitHub — no rebuild or Play Store update is needed when you edit them.

> The app repository (`Kaka-Doctor/Tenzi-za-Rohoni-Toleo-Jipya`) stays **private**
> (it contains the signing key and Firebase config), so the app cannot read it
> anonymously. This public repository holds only song text and app texts.

The app downloads:

- `content/config.json`
- `content/songs/<book>.json` (only when that book's `songsVersion` is raised)

> **IMPORTANT - editing a lyrics file alone does nothing.** After changing
> `content/songs/<book>.json` you MUST also open `content/config.json`, find
> that book's entry and increase its `songsVersion` (for example `1` → `2`, next
> time `2` → `3`). The app only downloads the lyrics file when the version in
> `config.json` is higher than the version already on the phone. Changes to
> `config.json` itself (home texts, book titles/counts/descriptions, notice) do
> not need a version bump.

After editing, the change reaches users the next time the app refreshes
(automatic when the home screen opens, or **Settings → Content updates →
Check for updates**). GitHub's raw-content cache may take a few minutes to
serve a fresh copy.

---

## 1. Files

| File | Purpose |
|---|---|
| `content/config.json` | Home screen texts, book titles / counts / descriptions, notice message |
| `content/songs/english.json` | English Hymns lyrics (389 songs) |
| `content/songs/tenzi.json` | Tenzi za Rohoni lyrics (161 songs) |
| `content/songs/mwimbieni.json` | Mwimbieni Bwana lyrics (440 songs) |
| `content/songs/injili.json` | Nyimbo za Injili lyrics (213 songs) |
| `content/songs/wokovu.json` | Nyimbo za Wokovu lyrics (336 songs) |
| `content/songs/sifa.json` | Nyimbo za Sifa lyrics (170 songs) |

---

## 2. Home screen content (`config.json` → `home`)

Each field is a plain string. Delete a field (or leave it empty) to fall back to
the text built into the app.

| Field | Where it appears |
|---|---|
| `toolbar_title` | Top bar title on the home screen |
| `hero_title` | Big title inside the orange header card |
| `hero_sub` | Small version/summary line under the title |
| `welcome` | "Welcome! Choose the Song Books Below:" line |
| `btn_bible` | Label of the "Download the Bible" button |
| `btn_fav` | Label of the "Favorites" button |

Example: change `"hero_sub": "Version 2.7 • 1,700+ Songs • Offline"` to anything
you like.

---

## 3. Books: title, number of songs, description page (`config.json` → `books`)

`books` is an ordered list. The order here is the order of the cards on the home
screen. Keep the six `id` values (`english`, `tenzi`, `mwimbieni`, `injili`,
`wokovu`, `sifa`) unchanged — the `id` is what links a card to its songs.

| Field | Meaning |
|---|---|
| `id` | Fixed book identifier (do **not** change) |
| `title` | Book name shown on the home card, intro page and song list |
| `count` | Number shown as "N Songs". If you omit it, the app uses the number of songs actually loaded |
| `description` | Text on the book's "About this song book" page. `{title}` is replaced by the book title and `{count}` by the song count |
| `songsVersion` | Version of the lyrics file (see section 4). Leave at `1` to use the lyrics built into the app |
| `songsFile` | Path of the lyrics file inside `content/` (normally `songs/<id>.json`) |

Example — change a description for Tenzi za Rohoni only:

```json
{
  "id": "tenzi",
  "title": "Tenzi za Rohoni",
  "count": 161,
  "songsVersion": 1,
  "songsFile": "songs/tenzi.json",
  "description": "This book called {title} has {count} songs, which you can use to sing and magnify our God through Jesus Christ."
}
```

---

## 4. Song lyrics (`content/songs/<book>.json`)

Every lyrics file uses the same format as the app bundle:

```json
{
  "title": "Tenzi za Rohoni",
  "language": "sw",
  "totalHymns": 161,
  "hymns": [
    {
      "number": 1,
      "title": "Mwokozi Umeokoa",
      "chorus": "Utukufu, Aleluya!\n...",
      "verses": ["Mwokozi umeokoa,\n...", "..."],
      "reference": "S.S. 629"
    }
  ]
}
```

- `number` = song number (integer), `title` = song title.
- `verses` = array of verse texts (each verse is one string, lines separated by `\n`).
- `chorus` = optional refrain (rendered right after verse 1).
- `reference` = optional last line in parentheses (e.g. `S.S. 629`).
- To **add** a song, append a new object with the next `number` and update `count`
  in `config.json`. To **remove** a song, delete its object (and update `count`).

### How to publish a lyrics change

1. Edit the book's file in `content/songs/` and commit.
2. In `content/config.json`, increase that book's `songsVersion` by 1
   (for example `1` → `2`; next time `3`, and so on).
3. Commit. The app sees the new `songsVersion`, downloads the book file once and
   stores it on the device (offline afterwards).

> The app only downloads a lyrics file when `songsVersion` is **greater than 1**
> and different from the version it already has. If a download fails or the JSON
> is invalid, the app safely keeps the lyrics it already had.

---

## 5. Notification icon message (`config.json` → `notice`)

The bell icon next to the Share button on the home screen shows a red dot when a
new message is waiting. Tapping the icon opens the message; after it has been
read the dot disappears. Each message is shown to every user once.

```json
"notice": {
  "id": "2027-01-01-hello",
  "title": "Notice",
  "message": "Welcome to Tenzi Toleo Jipya! New songs have been added.",
  "active": true
}
```

| Field | Meaning |
|---|---|
| `message` | The message text. Empty = no message |
| `active` | `true` to show the message, `false` to hide it |
| `title` | Dialog title (defaults to "Notice") |
| `id` | Unique ID for this message (e.g. the date). Change the `id` whenever you write a new message so the red dot appears again for everyone |

To remove the message, set `"message": ""` and `"active": false`.

---

## 6. Important rules

- Keep the files valid JSON (UTF-8, no trailing commas, double quotes only) and
  keep the same file names and folder layout (`content/config.json`,
  `content/songs/...`).
- Never put secrets, phone numbers, passwords or private data here — this
  repository is public and everyone can read it.
- The app validates everything it downloads: a broken file is ignored and the
  last working content stays on the user's device.
